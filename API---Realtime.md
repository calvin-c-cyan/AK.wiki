广告请求接口（Realtime）

用于SDK/开发者侧请求获得广告Campaign

参数(\*表示必传)：

| **设备参数**         | **描述**                                                                            |
|----------------------|-------------------------------------------------------------------------------------|
| client\_ip           | 客户端ip，如果是服务器请求必传，客户端请求勿传                                      |
| \*platform           | 平台，1-Android，2-iOS                                                              |
| \*os\_version        | 系统版本                                                                            |
| \*package\_name      | 当前应用包名                                                                        |
| \*app\_version\_name | 应用版本                                                                            |
| \*app\_version\_code | 应用版本号                                                                          |
| \*orientation        | 屏幕方向，1-竖屏，2-横屏                                                            |
| \*brand              | 设备品牌                                                                            |
| \*model              | 设备型号                                                                            |
| gaid                 | google advertising id                                                               |
| idfa                 | ios idfa                                                                            |
| mnc                  | mobile network code                                                                 |
| mcc                  | mobile country code                                                                 |
| \*network\_type      | 网络类型：2-2G,3-3G,4-4G,9-WIFI                                                     |
| \*language           | 系统语言，例：zh-CN                                                                 |
| \*timezone           | 时区，例：GMT+08:00                                                                 |
| useragent            | 浏览器useragent                                                                     |
| sdk\_version         | sdk版本                                                                             |
| gp\_version          | googlePlayVersionName                                                               |
| gpsv                 | googlePlayServiceVersionName                                                        |
| screen\_size         | 屏幕尺寸，1024x768                                                                  |
| \*d1                 | imei                                                                                |
| \*d2                 | mac                                                                                 |
| \*d3                 | android\_id                                                                         |
|                      |
| **业务参数**         | **描述**                                                                            |
| app\_id              | 应用id                                                                              |
| \*unit\_id           | 广告单元id，服务会根据unit\_id获取到后台配置的ad\_source等信息推送广告              |
| \*sign               | 加密标识，md5(app\_id + api\_key)                                                   |
| category             | 分类      1: 游戏    2: 应用       默认不根据分类过滤                                 |
| \*ad\_num            | 请求广告个数     min=1，max=20                                                     |
| exclude\_ids         | 需要排除的campaign\_ids，json\_encode编码的campaign\_id list，例：\[1, 2, 3, 4, 5\] |
| offset               | 数据位移，从第offset条数据开始获取                                                  |
| ad\_type             | 广告类型                                                                            |

说明：

参数分两部分，设备参数和业务参数

其中设备参数为多接口共用

业务参数仅本接口使用

返回：
