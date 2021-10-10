# 应该下载哪个映像(iso)来安装系统
(本文档及子文档均按**驿窗301条款**发布，**驿窗301条款**详细说明请参考这里：https://ycproject.cn/license/license.html)



对于系统安装，Debian官网提供了很多个版本的映像(iso)。那么，我们在安装时应该选择哪个iso？(这里的映像是指iso)

驿窗推荐到下面的链接1下载映像文件(DVD-1.iso)：****

链接1：

    https://cdimage.debian.org/cdimage/unofficial/non-free/cd-including-firmware/current/amd64/iso-dvd/

这个映像有以下特点：

    适用于普通个人电脑；
    可以离线安装，即安装时可以不连接网络；
    内含无线网卡固件，系统装好后无线网卡直接可用；

Debian官网提供的iso种类比较多，下面我们做一下相对全面的介绍，了解之后您就清楚应该如何选择iso 。
iso中都包括什么内容

windows提供的iso中，只包括windows系统，不包括应用软件；Debian不同，Debian提供的完整iso中，除了包括系统以外，还包括应用程序，比如办公软件LibreOffice等。

理论上，Debian官方仓库提供的软件包超过58000个，它们共同组成了 系统+应用。您可以随时通过网络来安装这些软件包，也可以把软件包下载到自己的本地再安装。

另外，除了Debian官方仓库提供的软件包，您也可以安装从其它渠道获得的符合debian系统要求的软件包，这增加了Debian系统可安装应用的种类和版本范围。
Free/non-free/official/unofficial

Debian仓库正式提供的软件包分两大类，一类是自由的(free)，另一类是非自由的(non-free)。

Debian对于free和non-free有明确的定义，具体请参考Debian关于 自由 的说明以及 DFSG 。简单来说，那些不开放源代码，或者虽然开放了源代码，但却不提供自由使用授权的软件，就是non-free的。而non-free的典型的就是无线网卡驱动，因为无线网卡驱动通常都是不开放源代码的。

Debian “official”提供的软件包，一定是自由的(free)。而那些non-free的软件包，Debian则以unofficial(非正式)方式提供。

    提示

    Y 驿窗注：unofficial的两种解释：非正式、非官方

    第一种，比如Debian CD Team制作的含有firmware的iso，称为unofficial iso；虽然归类为unofficial，但iso是由Debian开发人员制作，这种情况下我们把unofficial称为非正式。(非正式的iso)

    第二种，非Debian开发人员制作制作的iso，也归类为unofficial，这种情况下我们把unofficial称为非官方。(非官方的iso)

    (关于unofficial非正式、非官方的讨论请参考这个链接 )

所以，如果用户希望下载带有无线网卡驱动的iso，或者直接下载无线网卡驱动，那么一定要选择unofficial加上non-free。比如下面的链接2是无线网卡驱动目录，链接中带有unofficial/non-free字样：

链接2：

    https://cdimage.debian.org/cdimage/unofficial/non-free/firmware/bullseye/current/

从上面的解释可以看出，如果想下载带无线网卡驱动的安装映像，必须到unofficial/non-free目录下载。

当然，如果您对unofficial/non-free这样的字眼比较在意，希望使用official方式的iso，则可以到下面的链接3(official/free目录)下载安装映像，只不过需要额外处理一下无线网卡驱动而已：

链接3：

    https://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/

(这个链接中没有official/free字样，原因是Debian只对unofficial/non-free进行标注)

**小型安装映像**

上面的 链接1 下载的安装映像是一个比较大的文件(4GB)。另外，Debian还提供比较小的安装映像(400MB)，这种小的安装映像通常被命名为netins.iso，即映像中只提供基本引导程序/安装程序，其它在安装过程中需要的所有软件包都现从网络下载。这咱情况下，需要您的外网网络状况比较好才可以，否则非常耗时且有可能失败。下面是Debian 11.0的网络映像的下载链接4(official/free)：

链接4：

    https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-11.0.0-amd64-netinst.iso

    提示

    Y 驿窗注：对于个人和家庭用户，驿窗不推荐使用小型安装映像。

**云映像**

云映像不适用家用和办公场景。

**Live映像**

Live映像与上面提到的映像相比，除了可以安装系统以外，还能够在不安装系统的情况下，先体验一下系统的操作感觉。

把Live映像写到U盘后用U盘引导您的电脑，电脑就进入到一个真正的Debian系统中，您可以体验几乎所有的系统功能，比如浏览网页、安装/删除软件、存取数据、收发邮件等等。

Debian根据桌面环境类型的不同提供了多个Live映像，您可以根据兴趣和需要进行选择。下面的链接5是当前稳定版的Live映像目录(official/free)：

链接5：

    https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/

下面的链接6是包含无线网卡驱动的11.0.0的Live映像目录(unofficial/non-free)：

链接6：

    https://cdimage.debian.org/images/unofficial/non-free/images-including-firmware/11.0.0-live+nonfree/amd64/iso-hybrid/

    提示

    Y 驿窗注：体验用Live映像推荐unofficial/non-free

    如果您是在笔记本电脑上体验Debian系统，那么推荐您下载链接6的Live映像，原因是它包含无线网卡驱动，系统启动后直接就可以上网。而链接5下载的映像则比较麻烦，它没有无线网卡驱动。

    有一种例外情况，就是在虚拟机中体验Live映像。虚拟机是不需要无线网卡驱动的，所以使用链接5就可以。

使用Live映像前，有几个问题请了解：

    当前Live映像采用了Calamares安装工具，Debian是从Debian 10才开始使用这个工具的，使用它来安装系统是否会有什么问题，仍然需要观察。如果对稳定性有极致要求，那么不推荐用Live映像安装系统。

    每一种桌面环境，都对应不同的映像。换句话说，一个映像就只能体验一种桌面环境；如果想体验不同的桌面环境，必须下载不同的Live映像。

    体验前需要把映像写入U盘和重启电脑，所以，用虚拟机体验可能更方便，这样在体验时就不需要写入U盘，也不需要重启电脑。

未完结


