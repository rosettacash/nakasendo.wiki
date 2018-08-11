## 获取 SDK

SDK 打包为 Linux 的 tar 文件和 Windows 的可执行安装程序。有几个可用的软件包，您应该选择最适合您的操作系统和体系结构的软件包。

Linux 安装包是：

- `nakasendo-cryptosdk-Release64-1.0.0-Ubuntu.tar.gz` ：Ubuntu 64bit构建。
- `nakasendo-cryptosdk-Release32-1.0.0-Ubuntu.tar.gz` ：Ubuntu 32bit构建。
- `nakasendo-cryptosdk-Release64-1.0.0-Centos.tar.gz` ：Centos 64bit构建。
- `nakasendo-cryptosdk-Release32-1.0.0-Centos.tar.gz` ：Centos 32bit构建。

Windows 安装包是：

- `NakasendoSDKRelease64.exe` ：64位构建。
- `NakasendoSDKRelease32.exe` ：32位构建。

## 安装 SDK

### Linux 的

获取先前获得的存档文件并将其解压缩到方便的位置。例如，如果您只想在本地试用 SDK ，则它可以是您的主目录，或者它可以是文件系统上的全局可访问位置，例如，`/opt`，如果您希望将其提供给多个用户。

```bash
＃将存档复制到我的主目录 
$ cp nakasendo-cryptosdk-Release64-1.0.0-Ubuntu.tar.gz ~ 
$ cd  ~

＃解压缩 
$ tar -xzf nakasendo-cryptosdk-Release64-1.0.0-Ubuntu.tar.gz
```

解压后，您应该有一个`nakasendo-cryptosdk-Release64-1.0.0-Ubuntu`包含 SDK 文件的新目录（在上面的示例中）。该目录包含以下子目录：

- `doc`：SDK附带的文档。
- `examples`：一个简单的示例应用程序
- `include`：C++ 包含文件。
- `java`：Java API 文件。
- `lib`：SDK库.so文件。

### Windows

获取先前获得的安装程序包并运行它。它将提取 SDK 文件并在其下安装`Program Files\nakasendo`。该文件夹包含以下子文件夹：

- `doc`：SDK附带的文档。
- `examples`：一个简单的示例应用程序
- `include`：C ++包含文件。
- `java`：Java API文件。
- `lib`：SDK库.dll文件。

## 构建示例应用程序

### 准备工作

#### Linux

Linux 版本的 SDK 需要一个 C++11 编译器（我们建议使用gcc版本6），并且在用于构建任何应用程序之前，需要安装以下附加库/包：

- libcryptopp版本5.6.x或更高版本。
  - Ubuntu 包 libcrypto++-dev，libcrypto++6
  - Centos 包 cryptopp-devel，cryptopp
- Boost 版本1.63或以上。
  - Ubuntu 包 libboost1.63-dev，libboost-thread1.63.0
  - Centos 包需要从源代码安装。
- Java 版本1.8（仅当您希望使用Java API时）。
- 密钥管理库（libkeyutils）。
  - Ubuntu 包 libkeyutils1
  - Centos 包 keyutils-libs

您还需要对要在其上运行使用 SDK 构建的应用程序的任何 Linux 主机进行一些管理员更改，以增加该进程可用的安全内存资源量。

锁定的内存限制需要从默认的64K增加（您可以使用shell命令检查当前锁定的内存限制`ulimit -l`）。要执行此操作，您（或root用户）将需要编辑文件`/etc/security/limits.conf`并为您的用户名或所有用户创建一个条目以增加`memlock`限制。如果可能，请将新限制设置为`unlimited`。

内核密钥环限制也需要增加。为此，您需要以root 身份写入几个`/proc`文件，例如：

```bash
## echo 2500000 > /proc/sys/kernel/keys/maxbytes
## echo 25000 > /proc/sys/kernel/keys/maxkeys
```

或者，您可以编辑`/etc/sysctl.conf`以在重新启动后永久更改 /proc 文件。

#### Windows

Windows 版本的 SDK 需要先安装以下附加库/包，然后才能用于构建任何应用程序：

- CryptoPP 5.6.x或更高版本。
- Boost 版本1.63或以上。
- Java 版本1.8（仅当您希望使用Java API时）。

### 构建要求

无论你建立与您的应用程序`make`，`cmake`，`MS Visual Studio`或任何其他构建工具，还有，你必须采用一些共同的要求：

1. 必须将以下目录添加到包含路径：
  - 顶级SDK `include`目录。
2. 以下库必须与您的应用程序链接：
  - libcryptopp（或libcrypto++，取决于您的操作系统）。
  - boost_system 和 boost_thread。
  - `lib`目录中的nakasendo SDK库。

### 一个非常简单的 C++ 应用程序

一旦您有一个合适的环境设置并满足上面的构建要求，您就可以尝试使用SDK构建您的第一个简单应用程序。可以在`examples/c++/testapp`目录中找到示例简单应用程序，以及用于Linux的示例Makefile和用于Windows的Visual Studio项目/解决方案文件。

如果在标准位置安装了所需的库，那么提供的 Makefile 应该足以在大多数 Linux 平台上构建示例，但是 Visual Studio 项目几乎肯定需要在加载后进行修改以将 include 和库路径设置为指向依赖项安装在您的系统上。

此测试应用程序的源代码如下所示：

```cpp
#include <iostream>
#include <vector>

#include <interface/Key.h>
#include <interface/PubKey.h>
#include <native/KeyECSecp256k1.h>

using namespace nakasendo;
using namespace nakasendo::native;

int main()
{
    / *签名并验证消息* /

    //获取用于签名的任意消息
    //（此示例的内容不重要） 
    std::vector<uint8_t> message(16);

    //获取公钥和私钥
    KeyPtr key { std::make_unique<KeyECSecp256k1<>>() };
    PubKeyPtr pubKey { key->getPubKey() };

    //使用我们的私钥签名消息
    std::vector<uint8_t> signature { key->sign(message) };

    //使用相应的公钥验证签名的邮件
    if(pubKey->verify(message, signature))
        std::cerr << "Signature verified ok" << std::endl;
}
```

此应用程序仅演示如何使用公钥/私钥对签名和验证邮件。一旦构建并成功运行，它应该只打印`Signature verified ok`到命令行。

### 更多文档

有关使用 SDK 的更多详细信息，请参阅目录下的随附指南`doc/guides`和 API 接口参考`doc/api`。