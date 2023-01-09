ACPI Files            
* [SSDT-AWAC.aml](https://dortania.github.io/Getting-Started-With-ACPI/Universal/awac.html)(must)<br>
  * Trying to re-enable the old RTC clock that is compatible with macOS.<br>
尝试重新启用与 macOS 兼容的旧 RTC 时钟。
* [SSDT-EC-USBX.aml](https://dortania.github.io/Getting-Started-With-ACPI/Universal/ec-fix.html)(must)
  * On desktops, certain EC(Embedded Controller) isn't compatible with AppleACPIEC driver, to get around this we disable this device when running macOS.<br>
  在台式机上，某些 EC（嵌入式控制器）与 AppleACPIEC 驱动程序不兼容，为了解决这个问题，在运行 macOS 时禁用了此设备。
  * AppleBusPowerController will look for a device named EC, so we will want to create a fake device for this kext to load onto.<br>
AppleBusPowerController 将寻找一个名为EC的设备，因此我们将要为这个 kext 创建一个假设备(EC)以加载。
    * AppleBusPowerController also requires a USBX device to supply USB power properties for Skylake and newer, so we will bundle this device in with the EC fix.<br>
AppleBusPowerController 还需要一个 USBX 设备来为 Skylake 和更新版本提供 USB 电源属性，因此我们将把这个设备与 EC 修复程序捆绑在一起。
* [SSDT-PLUG.aml](https://dortania.github.io/Getting-Started-With-ACPI/Universal/plug.html)(must)
  * The purpose of SSDT-PLUG is to allow the kernel's XCPM(XNU's CPU Power Management) to manage our CPU's power management.<br>
SSDT-PLUG的目的是让内核的XCPM(XNU's CPU Power Management)来管理我们CPU的电源管理。
* [SSDT-RHUB.aml](https://dortania.github.io/Getting-Started-With-ACPI/Universal/rhub.html)(must)
  * So on 400 series motherboards, certain OEMs have broken the ACPI spec and this results in issues when booting into macOS. To fix this, we'll want to turn off the RHUB device and force macOS to manually rebuild the ports.(fix Root-device errors **on Asus and potentially MSI boards**.)<br>
因为在 400 系列主板上，某些 OEM 破坏了 ACPI 规范，这导致在启动到 macOS 时出现问题。要解决此问题，我们需要关闭 RHUB 设备并强制 macOS 手动重建端口。（在**华硕和部分的微星主板**上使用以修复Root-device错误）
* [SSDT-PMCR.aml](https://github.com/daliansky/OC-little/blob/master/06-%E6%B7%BB%E5%8A%A0%E7%BC%BA%E5%A4%B1%E7%9A%84%E9%83%A8%E4%BB%B6/SSDT-PMCR.md)(maybe must)
  * Adding APP9876.<br>
添加缺失的APP9876。
* [SSDT-SBUS-MCHC.aml](https://dortania.github.io/Getting-Started-With-ACPI/Universal/smbus.html)(optional)
  * AppleSMBusController
    * Aids with correct temperature, fan, voltage, ICH, etc readings.<br>
帮助获得正确的温度、风扇、电压、ICH 等读数。