# 搭建Maven仓库
## 缘起
- 公司内部的私有jar包或项目依赖但公共仓库没有的jar包，需要统一管理
- 私有jar包不多（大约10~20个），公司服务器资源有限，搭建Nexus私服有点浪费

## 如何搭建

* 创建GitHub仓库 **maven-repo**
* 创建文件夹 **d:/git-maven-repo** 作为本地仓库
* Maven部署jar包至本地仓库 **git-maven-repo**
* 提交本地仓库git-maven-repo至git仓库 **maven-repo**
* POM.xml配置仓库和依赖

### 1. 新建文件夹git-maven-repo作为本地git仓库

```bash
d:\>mkdir git-maven-repo
```

### 2. 将jar文件deploy至本地仓库git-maven-repo

示例: 部署ojdbc14-10.2.0.4.0.jar 至仓库 git-maven-repo
（这里使用Maven的deploy:deploy-file命令）
```bash
d:\>mvn deploy:deploy-file -Dmaven.test.skip=true -Dfile=d:/ojdbc14-10.2.0.4.0.jar -DgroupId=com.oracle -DartifactId=ojdbc14 -Dversion=10.2.0.4.0 -Dpackaging=jar -DrepositoryId=gary5z-maven-repo -Durl=file://d:/git-maven-repo/
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building Maven Stub Project (No POM) 1
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-deploy-plugin:2.7:deploy-file (default-cli) @ standalone-pom ---
Uploading: file://d:/git-maven-repo/com/oracle/ojdbc14/10.2.0.4.0/ojdbc14-10.2.0.4.0.jar
Uploaded: file://d:/git-maven-repo/com/oracle/ojdbc14/10.2.0.4.0/ojdbc14-10.2.0.4.0.jar (1520 KB at 13096.7 KB/sec)
Uploading: file://d:/git-maven-repo/com/oracle/ojdbc14/10.2.0.4.0/ojdbc14-10.2.0.4.0.pom
Uploaded: file://d:/git-maven-repo/com/oracle/ojdbc14/10.2.0.4.0/ojdbc14-10.2.0.4.0.pom (395 B at 64.3 KB/sec)
Downloading: file://d:/git-maven-repo/com/oracle/ojdbc14/maven-metadata.xml
Uploading: file://d:/git-maven-repo/com/oracle/ojdbc14/maven-metadata.xml
Uploaded: file://d:/git-maven-repo/com/oracle/ojdbc14/maven-metadata.xml (307 B at 37.5 KB/sec)
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1.146 s
[INFO] Finished at: 2018-09-05T10:21:00+08:00
[INFO] Final Memory: 7M/123M
[INFO] ------------------------------------------------------------------------
```

### 3. 上传GitHub仓库

新建批处理文件 git-init.bat
```bash
@echo off

cd d:/git-maven-repo

git init
git add d:/git-maven-repo/*
git commit -m "first commit"
git remote add origin https://github.com/gary5z/maven-repo.git
git push -u origin master

pause
```

运行 git-init.bat
```bash
d:\>git-init.bat
Reinitialized existing Git repository in d:/git-maven-repo/.git/
[master 7329388] first commit
 1 file changed, 14 insertions(+)
fatal: remote origin already exists.
Username for 'https://github.com': gary5z
Password for 'https://gary5z@github.com':
Counting objects: 3, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 603 bytes | 603.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/gary5z/maven-repo.git
   8b47516..7329388  master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```

### 4. 配置POM.xml

> 配置repository

    <!-- 设定主仓库，按设定顺序进行查找。 -->
    <repositories>
        <repository>
            <id>aliyun-repos</id>
            <name>aliyun Repository</name>
            <url>http://maven.aliyun.com/nexus/content/groups/public</url>
        </repository>
        <repository>
            <id>gary5z-maven-repo</id>
            <url>https://raw.githubusercontent.com/gary5z/maven-repo/master</url>
        </repository>
    </repositories>

说明：github使用raw.githubusercontent.com这个域名用于raw文件下载

> 配置dependency

    <dependencies>
        <dependency>
            <groupId>com.oracle</groupId>
            <artifactId>ojdbc14</artifactId>
            <version>10.2.0.4.0</version>
        </dependency>
    </dependencies>


## 关于maven deploy
The [deploy](https://maven.apache.org/plugins/maven-deploy-plugin/) plugin has 2 goals:
- [deploy:deploy](https://maven.apache.org/plugins/maven-deploy-plugin/deploy-mojo.html)  is used to automatically install the artifact, its pom and the attached artifacts produced by a particular project. Most if not all of the information related to the deployment is stored in the project's pom.
- [deploy:deploy-file](https://maven.apache.org/plugins/maven-deploy-plugin/deploy-file-mojo.html) is used to install a single artifact along with its pom. In that case the artifact information can be taken from an optionally specified pomFile, but can be completed/overriden using the command line.

说明：执行deploy，Maven会编译并生成依赖文件

```
maven-metadata.xml
maven-metadata.xml.md5
maven-metadata.xml.sha1
```

其中md5, sha1校验文件是用来保证这个meta文件的完整性。

maven在编绎项目时，会先尝试请求maven-metadata.xml，如果没有找到，则会直接尝试请求到jar文件，在下载jar文件时也会尝试下载jar的md5, sha1文件。

maven-metadata.xml文件很重要，如果没有这个文件来指明最新的jar版本，那么即使远程仓库里的jar更新了版本，本地maven编绎时用上-U参数，也不会拉取到最新的jar！

所以并不能简单地把jar包放到github上就完事了，一定要先在本地Deploy，生成maven-metadata.xml文件，并上传到github上。


* 参考：http://maven.apache.org/ref/3.2.2/maven-repository-metadata/repository-metadata.html
* Maven仓库关系参考：https://maven.apache.org/repository/index.html

## 关于git

> 初次提交

```bash
1. git init // 初始化本地git仓库

2. git add * // 添加文件索引添加至本地git仓库，* 表示当前目录所有文件

3. git commit -m "first commit" // 添加提交日志描述信息

4. git remote add origin https://github.com/gary5z/maven-repo.git   // 链接远程仓库，创建主分支。origin为远程仓库别名

5. git pull origin master // 把本地仓库的变化连接到远程仓库主分支

6. git push -u origin master // 把本地仓库的文件推送到远程仓库。origin为远程仓库别名，master为本地分支名
```

> 非初次提交

已创建本地仓库，下次提交远程仓库时，可以直接通过git add, git commit, git push命令提交更新。
```
d:\git-maven-repo>git add *           // 本次待提交内容

d:\git-maven-repo>git commit -m "update readme.md"     // 备注描述
[master 30fb437] update readme.md
 1 file changed, 20 insertions(+), 19 deletions(-)

d:\git-maven-repo>git push -u origin master            // 执行提交操作。origin为远程仓库标识，master为本地仓库标识
Username for 'https://github.com': gary5z              // 提交远程仓库，要求输入git用户名密码
Password for 'https://gary5z@github.com':
Counting objects: 3, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 380 bytes | 380.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/gary5z/maven-repo.git
   6f2ba15..30fb437  master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.

d:\git-maven-repo>git status                   // 可以用于查看本地仓库状态
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

git push -f 可以将本地文件强制提交覆盖远程仓库已有更新
```bash
d:\git-maven-repo>git push -f https://github.com/gary5z/maven-repo.git
Username for 'https://github.com': gary5z
Password for 'https://gary5z@github.com':
Counting objects: 16, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (8/8), done.
Writing objects: 100% (16/16), 1.41 MiB | 12.00 KiB/s, done.
Total 16 (delta 0), reused 0 (delta 0)
To https://github.com/gary5z/maven-repo.git
 + e535ea3...8b47516 master -> master (forced update)
```
