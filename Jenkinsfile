// =============================================================================
// firmament-take-out 持续集成流水线
// =============================================================================
// 运行形态：在常驻的 docker-builder 节点上运行，JDK 与 Maven 由 docker run 启动的
// 工具容器提供，构建镜像直接使用节点上的 Docker。节点只需要 Docker、git 和 ssh。
//
// 阶段顺序：拉代码 → 静态分析（Checkstyle + SpotBugs） → 单元测试 → 集成测试
//           → 打包 → 构建推送镜像 → 部署（仅 main 分支）
// =============================================================================

// 在 Maven 工具容器里执行一条 mvn 命令。
//   - Testcontainers 经节点的 Docker socket 创建 MySQL / Redis「兄弟」容器；工具容器用
//     host 网络，所以能通过 localhost 访问它们映射出来的端口。
//   - 关闭 Ryuk，残留容器由 post { always } 按本次构建的标签清理。
//   - 必须显式指定 user.home：镜像里没有 Agent uid 对应的用户。
//   - ~/.cache/jenkins-maven 由本节点的所有 Java 流水线共用并会并发写，因此每个 mvn 都
//     必须带 file-lock + file-gav 跨进程锁参数。
//
// ⚠️ 信任边界：能写 Docker socket，就等于拥有节点的 root 权限。凡是能让代码在测试阶段
// 执行的人都有这个能力，所以不要自动构建不可信的 PR。
def mvnRun(String mavenArgs) {
    withEnv(["MVN_CMD=${mavenArgs}"]) {
        sh '''
        set -eu
        maven_repo="$HOME/.cache/jenkins-maven/repository"
        mkdir -p "$maven_repo"
        docker run --rm --init --network host \\
            --label "dev.kaiwen.it.build=$IT_BUILD_TAG" \\
            --user "$(id -u):$(id -g)" --group-add "$(stat -c %g /var/run/docker.sock)" \\
            --cpus 2 --memory 4g \\
            -v "$WORKSPACE:$WORKSPACE" -w "$PWD" \\
            -v "$maven_repo:/var/cache/maven/repository" \\
            -v /var/run/docker.sock:/var/run/docker.sock \\
            -e HOME=/tmp -e JAVA_TOOL_OPTIONS=-Duser.home=/tmp -e CI=true \\
            -e TESTCONTAINERS_HOST_OVERRIDE=localhost -e TESTCONTAINERS_RYUK_DISABLED=true \\
            -e "FIRMAMENT_IT_BUILD_TAG=$IT_BUILD_TAG" \\
            --entrypoint sh "$MAVEN_IMAGE" -euc "mvn -B -ntp \\
                -Dmaven.repo.local=/var/cache/maven/repository \\
                -Daether.syncContext.named.factory=file-lock \\
                -Daether.syncContext.named.nameMapper=file-gav \\
                $MVN_CMD"
        '''
    }
}

pipeline {
    // 在标签为 docker-builder 的常驻 Jenkins 节点上运行（直接使用节点的 Docker，不再创建
    // Kubernetes Pod）。Node / Maven 等工具由 docker run 提供：工作区按相同路径挂载，容器
    // 使用 Agent 的 uid/gid，这样 cleanWs() 才能删掉它们写出的全部文件。
    agent { label 'docker-builder' }

    options {
        skipDefaultCheckout()
        timeout(time: 40, unit: 'MINUTES')
        timestamps()
        // 同一分支串行构建，避免两次部署互相覆盖
        disableConcurrentBuilds()
    }

    environment {
        MAVEN_IMAGE = 'maven:3.9.12-eclipse-temurin-17'

        // 本次构建的唯一标识，用作 Testcontainers 容器的 Docker 标签。
        // 集成测试给它起的每个容器都打上这个标签，末尾 post { always } 就能只删
        // 属于本次构建的容器，不会误伤同一节点上并发构建正在使用的容器。
        //
        // BUILD_TAG 是 Jenkins 内置变量，形如 jenkins-<任务名>-<构建号>；多分支
        // 流水线的任务名含 '/' 等字符，这里统一替换成 '-' 以免影响标签匹配。
        IT_BUILD_TAG = "${env.BUILD_TAG}".replaceAll('[^A-Za-z0-9_.-]', '-')
    }

    stages {
        stage('1. 拉取代码') {
            steps {
                checkout scm
            }
        }

        stage('2. 静态代码分析') {
            steps {
                // SpotBugs（字节码缺陷） + Checkstyle（源码约定）静态分析门禁。
                //
                // 为什么放在测试之前：静态分析不依赖数据库/Redis，只需编译产物，
                // 一两分钟内就能给出反馈；风格或低级缺陷没必要等到跑完测试才暴露。
                //
                // 命令拆解：
                //   - checkstyle:check 只读源码，不需编译；显式列出保证阶段自含。
                //   - compile 产出 SpotBugs 所需的 class（validate 阶段还会自动跑一遍
                //     绑定的 checkstyle:check，与上面的显式调用规则完全一致）。
                //   - spotbugs:check 分析编译产物，超过阈值（Medium）即失败。
                // 配置文件（checkstyle.xml / spotbugs-exclude.xml）在仓库根目录，
                // 两个插件都按工作目录的相对路径解析，必须在仓库根目录执行 mvn——
                // 与 Jenkins 检出布局一致。
                //
                // 报告归档：checkstyle-result.xml 与 spotbugsXml.xml 供下载复查；
                // 后续阶段的 clean 会清理 target，所以必须在本阶段内立即归档。
                mvnRun 'checkstyle:check compile spotbugs:check'
                archiveArtifacts artifacts: '**/target/checkstyle-result.xml, **/target/spotbugsXml.xml', allowEmptyArchive: true
            }
        }

        stage('3. 单元测试') {
            steps {
                // 单元测试都是切片测试（@WebMvcTest 只加载 Web 层、其余依赖用
                // Mockito 打桩），不连数据库、Redis 或任何外部服务，因此跑得快
                // 且无需额外准备环境。也不激活 prod profile，避免把生产密钥带进测试。
                //
                // -Dtest 的 '!' 前缀是排除语法：跑除 dev.kaiwen.it 包以外的全部测试，
                // 集成测试留给下一阶段。failIfNoSpecifiedTests=false 让筛选后没有
                // 匹配用例的模块直接跳过，而不是判定构建失败。
                mvnRun "-pl firmament-server -am clean test -Dtest='!dev.kaiwen.it.**' -Dsurefire.failIfNoSpecifiedTests=false -Djacoco.exec.file=jacoco-ut.exec"
            }
        }

        stage('4. 集成测试') {
            steps {
                // 集成测试启动完整 Spring 上下文，配 Testcontainers 拉起真实的 MySQL 和
                // Redis 来跑 REST 接口，因此覆盖到 SQL 方言、事务、缓存等 Mock 测不到的行为。
                //
                // 这些数据库容器由宿主节点的 Docker 守护进程创建（经挂载的 socket），
                // 与 Maven 工具容器并列而非嵌套在内；每次构建全新创建、测完销毁，互不干扰。
                // IntegrationTestBase 读取 FIRMAMENT_IT_BUILD_TAG，给它创建的容器打上本次构建的标签，
                // 供末尾 post 阶段做兜底清理
                mvnRun "-pl firmament-server -am test -Dspring.profiles.active=it -Dtest='dev.kaiwen.it.**' -Dsurefire.failIfNoSpecifiedTests=false -Djacoco.exec.file=jacoco-it.exec"
                // 合并单元测试与集成测试的 JaCoCo exec 并生成报告
                mvnRun '-pl firmament-common,firmament-server jacoco:merge@merge-coverage jacoco:report@report-merged'
                archiveArtifacts artifacts: '**/target/site/jacoco/**', allowEmptyArchive: true
            }
        }

        stage('5. Maven 打包') {
            steps {
                // 跳过测试：前两个阶段已经跑过全部单元与集成测试，
                // 这里只要产出 Jar，重复跑一遍纯属浪费构建时间。
                echo '构建 Jar 包...'
                mvnRun 'clean package -DskipTests'
            }
        }

        stage('6. 构建并推送 Docker 镜像') {
            // changeRequest() 在构建来自 Pull Request 时为真。PR 只需验证代码能过测试，
            // 不该往镜像仓库推产物，因此这一步跳过。
            when {
                not { changeRequest() }
            }
            steps {
                script {
                    def gitCommit = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
                    def branchName = env.BRANCH_NAME ?: sh(returnStdout: true, script: 'git rev-parse --abbrev-ref HEAD').trim()
                    echo "当前分支: ${branchName}, Commit Hash: ${gitCommit}"

                    // 标签策略：Git tag → tag 名 + latest；main 分支 → commit 号 + 构建号 + latest；
                    // 其他分支 → dev-<分支名>-<commit>，便于区分来源且不覆盖主线镜像。
                    def tags
                    if (env.TAG_NAME) {
                        tags = [env.TAG_NAME, 'latest']
                    } else if (branchName == 'main' || branchName == 'master') {
                        tags = ["commit-${gitCommit}", "build-${env.BUILD_NUMBER}", 'latest']
                    } else {
                        def safeBranchName = branchName.replace('/', '-').replace('_', '-')
                        tags = ["dev-${safeBranchName}-${gitCommit}"]
                    }

                    withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        withEnv(["IMAGE_TAGS=${tags.join(' ')}"]) {
                            // 节点上的 Docker 由多个构建共用，先用本次构建独有的本地标签构建，
                            // 再打正式标签，避免并发构建互相替换 latest。
                            sh '''
                                set -eu
                                # 节点是常驻的：登录信息放在工作区之外的临时目录，用完即删
                                export DOCKER_CONFIG="$WORKSPACE_TMP/docker-config"
                                trap 'rm -rf "$DOCKER_CONFIG"' EXIT
                                mkdir -p "$DOCKER_CONFIG"
                                echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                                image="$DOCKER_USER/firmament-server"
                                local_image="firmament-server-ci:$(echo "$IT_BUILD_TAG" | tail -c 100 | sed 's/^[.-]*//')"
                                docker build -t "$local_image" -f firmament-server/Dockerfile ./firmament-server
                                for tag in $IMAGE_TAGS; do
                                    docker tag "$local_image" "$image:$tag"
                                    docker push "$image:$tag"
                                    docker image rm "$image:$tag" || true
                                done
                                docker image rm "$local_image" || true
                            '''
                        }
                    }
                }
            }
        }

        stage('7. 部署到服务器') {
            // 只有合入 main 后的构建才部署；PR 构建即便目标分支是 main 也不部署。
            when {
                allOf {
                    branch 'main'
                    not { changeRequest() }
                }
            }
            steps {
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'hz-ssh-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER'),
                    string(credentialsId: 'hz-host', variable: 'SERVER_HOST'),
                    string(credentialsId: 'docker-username', variable: 'DOCKER_USERNAME'),
                    file(credentialsId: 'application-prod-env', variable: 'APP_ENV_FILE')
                ]) {
                    // 私钥直接使用 Jenkins 的临时凭据文件，不复制到共用的 ~/.ssh；部署脚本经 SSH
                    // 标准输入执行，不在工作区或服务器上留下临时脚本。
                    sh '''
                    set +x  # keep encoded credentials out of the log
                    set -eu
                    ssh -i "$SSH_KEY" -o IdentitiesOnly=yes -o BatchMode=yes -o StrictHostKeyChecking=accept-new "$SSH_USER@$SERVER_HOST" 'mkdir -p /opt/firmament/config'
                    scp -i "$SSH_KEY" -o IdentitiesOnly=yes -o BatchMode=yes -o StrictHostKeyChecking=accept-new "$APP_ENV_FILE" "$SSH_USER@$SERVER_HOST:/opt/firmament/config/application-prod.env.tmp"

                    echo "正在远程执行部署脚本..."
                    ssh -i "$SSH_KEY" -o IdentitiesOnly=yes -o BatchMode=yes -o StrictHostKeyChecking=accept-new "$SSH_USER@$SERVER_HOST" "IMAGE='$DOCKER_USERNAME/firmament-server:latest' bash -s" <<'REMOTE'
set -e
echo "正在拉取镜像: $IMAGE"
docker pull "$IMAGE"

cd /opt/firmament/config
chmod 600 application-prod.env.tmp
mv -f application-prod.env.tmp application-prod.env

docker rm -f firmament-server || true
docker run -d \\
  --name firmament-server \\
  --restart=unless-stopped \\
  --network firmament_app-network \\
  --env-file /opt/firmament/config/application-prod.env \\
  -p 127.0.0.1:8080:8080 \\
  "$IMAGE"
REMOTE
                    '''
                }
            }
        }
    }

    // post 块无论构建成功、失败还是被取消都会执行，用来做收尾清理。
    post {
        always {
            // 兜底删除集成测试残留的容器。
            //
            // 正常路径下 Testcontainers 会在测试进程退出时自行清理（Ryuk 已禁用，见
            // 文件开头的说明）；但构建被取消或进程被强杀时来不及清理，容器就滞留在节点上
            // 长期占用内存和端口。这里按本次构建的专属标签精确删除，因此不会影响
            // 同一节点上其他正在进行的构建。
            script {
                try {
                    sh '''
                        echo "清理本次构建残留的 Testcontainers 容器（标签: $IT_BUILD_TAG）"
                        stray=$(docker ps -aq --filter "label=dev.kaiwen.it.build=$IT_BUILD_TAG" || true)
                        if [ -n "$stray" ]; then
                            docker rm -f $stray || true
                        else
                            echo "无残留容器"
                        fi
                    '''
                } catch (err) {
                    // 清理属于尽力而为：节点上的 Docker 不可用时，
                    // 不应因此把本来成功的构建判为失败。
                    echo "Testcontainers 残留清理跳过: ${err}"
                }
            }
            // 清空工作区，释放节点磁盘
            cleanWs()
        }
    }
}
