nakasendo Java SDK 库包含一个 Java 实现，它充当 Wrapper，用于与本机 nakasendo SDK 进行通信。它允许 Java 应用程序与 nakasendo SDK 进行通信。本文档概述了如何在工作区中使用 Java 库（jar）文件，并在部署系统时使用库。

## 准备工作

### Linux

Linux 版本的 SDK 需要先安装以下附加库/包才能用于构建任何应用程序：

- libcryptopp版本5.6.x.
  - Ubuntu 包 libcrypto++-dev，libcrypto++6
  - Centos 包 cryptopp-devel，cryptopp
- Boost 版本1.63或以上。
  - Ubuntu 包 libboost1.63-dev，libboost-thread1.63.0
  - Centos 包需要从源代码安装。
- Java 1.8或更高版本。
- 密钥管理库（libkeyutils）。
  - Ubuntu 包 libkeyutils1
  - Centos 包 keyutils-libs

您还需要对要在其上运行使用 SDK 构建的应用程序的任何 Linux 主机进行一些管理员更改，以增加该进程可用的安全内存资源量。

该锁定的内存限制需要从默认的64K（您可以使用shell命令查看当前锁定的内存限制增加`ulimit -l`）。要执行此操作，您（或root用户）将需要编辑文件`/etc/security/limits.conf`并为您的用户名或所有用户创建一个条目以增加`memlock`限制。如果可能，请将新限制设置为`unlimited`。

内核密钥环限制也需要增加。为此，您需要以 root 身份写入几个`/proc`文件，例如：

```
  ## echo 2500000 > /proc/sys/kernel/keys/maxbytes
  ## echo 25000 > /proc/sys/kernel/keys/maxkeys
```

或者，您可以编辑`/etc/sysctl.conf`以在重新启动后永久更改/ proc文件。

### Windows

Windows 版本的 SDK 需要先安装以下附加库/包，然后才能用于构建任何应用程序：

- CryptoPP 版本5.6.x.
- Boost 版本1.63或以上。
- Java 1.8或更高版本。

应用程序需要调用`Platform.create()`以初始化 JNI 环​​境。所述锁定存储器限制在内部设置为通过缺省值`Platform.create()`（如果默认大小不足以它可以通过改变`setLimit(long nLimit)`方法）。

## 开始

要开始使用，最好安装最新的 JDK 和 Maven。

### 设置环境变量

#### Linux

修改LD_LIBRARY_PATH环境变量以包括本机库所在的目录。

`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/path/to/nakasendo/lib/`

要永久导出变量，请将其放入shell的配置文件脚本中（例如，在bash中，它可以是〜/.bash_profile，〜/.bashrc或〜/.profile文件）。

#### Windows

修改PATH环境变量以包括本机库所在的目录。

在Windows 10中，您可以通过以下方式执行此操作：“控制面板” ->“系统和安全” ->“系统” ->“环境变量” ->“系统变量” ->“路径”

### 从命令行构建

一旦你在C：\nakasendoSDK\（或Linux上的/opt/nakasendoSDK）下安装软件包 - 建议导出java库，即C：\nakasendoSDK\java\nakasendo-1.0.0.jar（或/opt/Linux上的nakasendoSDK/java/nakasendo-1.0.0.jar）到您的maven存储库（本地或远程）。

要导出nakasendo-1.0.0.jar，请运行以下maven命令：

#### 将jar部署到本地存储库
```
mvn install:install-file
-Dfile=nakasendo-1.0.0.jar
-DgroupId=com.nakasendo.sdk
-DartifactId=nakasendo-java-SDK-library
-Dversion=1.0.1
-Dpackaging=jar
```

#### 将jar部署到远程存储库
```
mvn deploy:deploy-file
-DgroupId=com.nakasendo.sdk
-DartifactId=nakasendo-java-SDK-library
-Dversion=1.0.0
-Dpackaging=jar
-Dfile=nakasendo-1.0.0.jar
-DrepositoryId=maven-releases -Durl=http://x.x.x.x:8081/repository/maven-releases
```

一旦能够成功将jar导出到存储库，只需将该依赖项添加到项目pom.xml文件中，如下所示：

```
<dependency>
      <groupId>com.nakasendo.sdk</groupId>
      <artifactId>nakasendo-java-SDK</artifactId>
      <version>1.0.0</version>
</dependency>
```

添加nakasendo sdk maven依赖项后，运行

```
mvn clean install
```

Nakasendo java 库将添加到项目依赖项中。

### 从IDE构建

如果您不想将 nakasendo jar 导出到存储库，则可以手动配置工作区。

#### 如果您正在使用Eclipse
您可以通过右键单击在Eclipse中添加jar

1. 项目 ->构建路径 ->配置构建路径。
2. 在“库”选项卡下，单击“添加JAR”或“添加外部JAR”
3. 并选择 Nakasendo JAR 并单击“应用”。

#### 如果您使用的是IDEA IntelliJ

在 IntelliJ IDEA 中添加外部 jar 的步骤：

1. 单击工具栏中的“文件”
2. 项目结构（Windows / Linux上的CTRL + SHIFT + ALT + S）
3. 在左侧面板中选择Modules
4. 依赖选项卡
5. '+' -> JAR或目录

## 一个非常简单的Java应用程序

一旦您有一个合适的环境设置并满足上面的构建要求，您就可以尝试使用SDK构建您的第一个简单应用程序。可以在`examples/java/testapp`目录中找到示例简单应用程序。此应用程序的来源也如下所示：

```java
package testapp;

import com.nakasendo.Platform;
import com.nakasendo.PubKey;
import com.nakasendo.Key;
import com.nakasendo.KeyECSecp256k1;
import com.nakasendo.JniException;

public class testapp {
    private static final Platform platform = Platform.create();

    public static void main(String[] args) {
        try {
             /* 签名并验证消息 */

            // 获取用于签名的任意消息
            //（此示例的内容不重要）
            final String message = "Sample message for signing";

            // 获取公钥和私钥
            Key key = KeyECSecp256k1.create();
            PubKey pubKey = key.getPubKey();

            // 使用我们的私钥对消息进行签名
            final byte[] signature = key.sign(message.getBytes());

            // 使用相应的公钥来验证签名的消息
            if(pubKey.verify(message.getBytes(), signature)) {
                System.out.println("Signature verified ok");
            }
        } catch (JniException e) {
            // TODO自动生成的catch块 
            e.printStackTrace();
        }
    }
}
```

此应用程序仅演示如何使用公钥/私钥对签名和验证邮件。一旦构建并成功运行，它应该只打印`Signature verified ok`到命令行。

## 更多文档
有关使用SDK的更多详细信息，请参阅目录下的随附指南`doc/guides`和API接口参考`doc/api`。