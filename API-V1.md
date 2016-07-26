# 1. 广告请求接口（Realtime）

### 参数：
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
| \*timestamp          | 时间戳（long）                                                                         |
|                      |
| **业务参数**          | **描述**                                                                            |
| app\_id              | 应用id                                                                              |
| \*unit\_id           | 广告单元id，服务会根据unit\_id获取到后台配置的ad\_source等信息推送广告              |
| \*sign               | 加密标识，加密标识，md5(package\_name+'-'+timestamp+'-'+'cosiehl6789a**(%$)-12poiuhj,vktoihopbaposiuqh')                                                   |
| category             | 分类      1: 游戏    2: 应用       默认不根据分类过滤                                 |
| \*ad\_num            | 请求广告个数     min=1，max=20                                                     |
| pkg                  | 包名，如此参数有值，则返回该包名和国家地区对应的campaign                              |
| exclude\_ids         | 需要排除的campaign\_ids，json\_encode编码的campaign\_id list，例：\[1, 2, 3, 4, 5\] |
| offset               | 数据位移，从第offset条数据开始获取                                                  |
| ad\_type             | 广告类型                                                                            |

### 说明：
参数分两部分，设备参数和业务参数    
其中设备参数为多接口共用    
业务参数仅本接口使用    
    

    
### 返回：

请求返回包含状态码，信息msg，以及数据

| **字段** | **描述**                 |
|--------|----------------------------|
| status | 返回码                     |
| msg    | 信息                       |
| data   | 数据（具体数据格式见下表） |

数据中一个row的数据如下：

| **字段**      | **描述**                                  |
|---------------|-------------------------------------------|
| campaignId    |                                           |
| impressionUrl | 展示统计                                  |
| clickUrl      | 点击url                                   |
| packageName   | 包名                                      |
| iconUrl       | icon图标地址                              |
| appName       | app名称，creative里设置的Title            |
| appDesc       | app描述，creative里设置的Text             |
| appScore      | app评分，可能为1位小数                    |
| imageUrl      | creative图片地址，不一定有                |
| imageSize     | imageUrl的图片大小，如：320x480，不一定有 |
| dataUrl       | apk包的下载地址                           |
| preClick      | 是否允许预点击                            |

**状态码**

| status | msg                    |
|--------|------------------------|
| 1      | success                |
| 101    | no ads                 |
| 102    | param p does not exist |
| 103    | bad p param!           |
| 104    | appId Invalid          |
| 105    | app Platform Error     |
| 106    | app status error       |
| 201    | sign error!            |

### 返回示例：



```
{
    "status": 1,
    "msg": "success",
    "data": {
        "ad_type": 1,
        "campaigns": [
            {
                "id": 1,
                "impression_url": "http://127.0.0.1/adn_net/impression?token=54f6a22273a9f6580a000971&sign=tXWo8YoZf7306714&timestamp=1425449503",
                "click_url": "http://127.0.0.1/adn_net/click?token=54f6a22273a9f6580a000981&sign=aAavDASV4a06225f&timestamp=1425449503&cid=2138&aid=1",
                "package_name": "com.apusapps.launcher",
                "icon_url": "http://d11kdtiohse1a9.cloudfront.net/common/2015/01/23/142199355187006.pngxxx",
                "appName": "APUS Launcher-Small,Fast,Boost",
                "appDesc": "5-stars rated over 1 million, and installed on over 90 million devices in over 235 countries.",
                "appScore": "4.5",
                "image_url": "",
                "image_size": "",
                "dataUrl": "http: //d11kdtiohse1a9.cloudfront.net/common/2015/01/23/142199355187006.apk",
                "pre_click": 1
            }
        ]
    }
}
```
   
   
   
   
# 2. 数据收集接口

### 参数：
| **设备参数**         | **描述**                                                                            |
|----------------------|-------------------------------------------------------------------------------------|
| 同上           | 客户端ip，如果是服务器请求必传，客户端请求勿传                                      |
|                      |
| **业务参数**         | **描述**                                                                            |
| data                 | 上报的数据，为**base64后**的json串，json数据格式见下表                                 |
| sign                 | 加密标识，md5(package\_name+'-'+timestamp+'-'+'cosiehl6789a**(%$)-12poiuhj,vktoihopbaposiuqh')              |                        
   
### json数据中一个row的数据如下：
   
| **字段**      | **描述**                                  |
|---------------|-------------------------------------------|
| clickUrl      | 点击url                                   |
| packageName   | 包名                                      |
| dataUrl       | apk包的下载地址                           |

### 数据示例：

```
[
    {
        "click_url": "http://127.0.0.1/adn_net/click?token=54f6a22273a9f6580a000981&sign=aAavDASV4a06225f&timestamp=1425449503&cid=2138&aid=1",
        "package_name": "com.apusapps.launcher",
        "dataUrl": "http: //d11kdtiohse1a9.cloudfront.net/common/2015/01/23/142199355187006.apk"
    },
    {
        "click_url": "http://127.0.0.1/adn_net/click?token=54f6a22273a9f6580a000981&sign=aAavDASV4a06225f&timestamp=1425449503&cid=2138&aid=1",
        "package_name": "com.apusapps.launcher",
        "dataUrl": "http: //d11kdtiohse1a9.cloudfront.net/common/2015/01/23/142199355187006.apk"
    },
    {
        "click_url": "http://127.0.0.1/adn_net/click?token=54f6a22273a9f6580a000981&sign=aAavDASV4a06225f&timestamp=1425449503&cid=2138&aid=1",
        "package_name": "com.apusapps.launcher",
        "dataUrl": "http: //d11kdtiohse1a9.cloudfront.net/common/2015/01/23/142199355187006.apk"
    }
]
```

   
### 返回：

请求返回包含状态码，信息msg

| **字段** | **描述**                 |
|--------|----------------------------|
| status | 返回码                     |
| msg    | 信息                       |



    
    
    