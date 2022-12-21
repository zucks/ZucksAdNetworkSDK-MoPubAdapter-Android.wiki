<details>
<summary>Zucks Ad Network MoPub Mediation Adapter is no longer supported.</summary>

## Changelog

Changelog is here:

- https://github.com/zucks/ZucksAdNetworkSDK-Maven/releases

## Prerequisites

- You will need a Zucks Ad Network account.
- You will need a MoPub account.

## Supported platforms

Andorid 4.4+

## Supported Ad formats

- Banner(320x50)
- Medium(300x250)
- Fullscreen
- Native
- Rewarded video

## Integration Steps

- Creating a Zucks Ad Network Ad Unit
- Setting up MoPub custom network
- Incorporate SDK
    - Incorporate MoPub SDK
    - Incorporate Zucks Ad Network SDK and MoPub mediation adapter

## Creating a Zucks Ad Network Ad Unit

Create a Zucks Ad Network ad unit with reference to <a href="https://github.com/zucks/ZucksAdNetworkDocuments/blob/master/media/dashboard/Zucks-Ad-Network-creating-apps-and-ad-units-en.md" target="_blank">this document.</a>

- To create inventory corresponding to Banner or Medium, select `バナー広告` from `広告の種類`
- To create inventory corresponding to Fullscreen, select `全画面(縦)インタースティシャル` from `広告の種類`
- To create inventory corresponding to Native, select `ネイティブ広告` from `広告の種類` and select `ネイティブ標準(114x114)` or `ネイティブビッグバナー(1200x628)` from `枠のサイズ`

## Setting up MoPub custom network

Set up a custom event class to link with Zucks Ad Network on the MoPub dashboard.

1. Open the Networks tab, add a network from "New network" and select the Custom SDK network of Custom networks.
2. Set the following in "Custom Event Class" of Ad Unit for which mediation is to be set.
    - Banner, Medium : `com.mopub.mobileads.ZucksBanner`
    - Fullscreen : `com.mopub.mobileads.ZucksFullscreen`
    - Native : `com.mopub.nativeads.ZucksNative`
    - Rewarded video : `com.mopub.mobileads.ZucksRewardedAd`
3. Set the Frame ID obtained on Zucks Ad Network dashboard to "Custom Event Class Data" as follows.

        {"frame_id":"<Enter your Zucks Frame ID here>"}

<img src="img/mopub_configure_mediation.png">

Refer to the <a href="https://developers.mopub.com/docs/ui/networks/#unsupported-network-setup" target="_blank">MoPub documentation</a> on how to set up a custom network.

## Incorporate MoPub SDK

※ If you have already installed MoPubSDK, go to [Incorporate Zucks Ad Network SDK and MoPub mediation adapter](#incorporate-zucks-ad-network-sdk-and-mopub-mediation-adapter)

Incorporate SDK with reference to <a href="https://developers.mopub.com/publishers/android/integrate/" target="_blank">this link</a>

### Implement ads

#### Banner / Medium

Implement with referring to the document provided by MoPub.

- https://developers.mopub.com/publishers/android/banner/

#### Fullscreen

Implement with referring to the document provided by MoPub.

- https://developers.mopub.com/publishers/android/banner/

#### Native

Implement with referring to the document provided by MoPub.

- https://developers.mopub.com/publishers/android/native-adplacer/

#### Rewarded video

Implement with referring to the document provided by MoPub.  
Also, Implement the `Lifecycle Callbacks` described in Step 5.

- https://developers.mopub.com/publishers/android/rewarded-video/

### Incorporate Zucks Ad Network SDK and MoPub mediation adapter

#### Using Gradle

Add the following settings to `build.gradle`.

```
repositories {
  maven {
    url 'https://github.com/zucks/ZucksAdNetworkSDK-Maven/raw/master/'
  }
}
 
dependencies {
  implementation 'net.zucks:zucks-ad-network-mopub-adapter:4.8.6.0'
}
```

#### Manually

ZucksAdNetworkSDK MoPubMediation Adapter for Android has been supported only distribution through Maven since v1.3.0.

<details>
<summary>Download previous version (v1.2.0)</summary>

- Download Zucks Ad Network SDK from <a href="https://github.com/zucks/ZucksAdNetworkSDK-Android/releases/latest" target="_blank">this link</a>
- Download the MoPub mediation adapter from <a href="https://github.com/zucks/ZucksAdNetworkSDK-MoPubAdapter-Android/releases/latest" target="_blank">this link</a>
- Add `ZucksAdNetworkSDK-x.x.x.jar` and `ZucksAdNetworkMoPubAdapter-x.x.x.jar` to the `libs` directory.
- Add the following settings to `build.gradle` as necessary.
```
dependencies {
  implementation fileTree(dir: 'libs', include: ['*.jar'])
}
```
- Sync Project with Gradle Files.

</details>

#### Configure additional network

Initialize MoPub with `com.mopub.mobileads.ZucksAdapterConfiguration` as Additional Network.

```java
MoPub.initializeSdk(
        /* Context */,
        new SdkConfiguration.Builder(/* Ad Unit ID */)
                .withAdditionalNetwork(ZucksAdapterConfiguration.class.getName())
                // ...
                .build(),
        /* SdkInitializationListener */
);
```

If your specified Log Level is `INFO` or greater, will output the following logs.

```
I/MoPub: [com.mopub.common.MoPub$InternalSdkInitializationListener][onInitializationFinished] SDK initialized and ready to display ads.
    Initialized adapters:
    ZucksAdapterConfiguration: Adapter version <Adapter Version>, SDK version <SDK Version>
```

</details>
