This document explains integration lemma capacitor plugin in your capacitor application. It helps to monetise your app using lemma video ads.

## Install npm package
### Add below lines in android projects settings.gradle
```
include ':lemmavideosdk'
project(':lemmavideosdk').projectDir = new File('../node_modules/capacitor-lemmasdk/android/lemmavideosdk')

```

## Code integration

### Initialize
```
LemmaSDK.initialize({});
```

### Show video

```
const options: AdOptions = {
  pubId: '1',
  adUnitId: '3100',
  height: 60,
  bottomMargin:64,
  baseServerURL:'https://pubads.g.doubleclick.net/gampad/ads?sz=640x480&iu=/124319096/external/single_ad_samples&ciu_szs=300x250&impl=s&gdfp_req=1&env=vp&output=vast&unviewed_position_start=1&cust_params=deployment%3Ddevsite%26sample_ct%3Dlinear&correlator='
};

LemmaSDK.showVideoAd(options)
.then(
  async (value: any) => {
    console.log(value);  // true
    await Toast.show({
      text: 'Showing Lemma Video Ad.'
    })
  },
  (error: any) => {
    console.error(error); // show error
  }
);
```

### Remove video ad

```
LemmaSDK.removeVideoAd()
.then(
  async (value: any) => {
    console.log(value);  // true
    await Toast.show({
      text: 'Showing Lemma Video Ad.'
    })
  },
  (error: any) => {
    console.error(error); // show error
  }
);
```
### Listeners

```
// Subscibe Banner Event Listener
LemmaSDK.addListener('onAdEvent', async (info: any) => {
  console.log('onAdEvent Ad. -> '+JSON.stringify(info));
});

// Subscibe Banner Event Listener
LemmaSDK.addListener('onAdError', async (info: any) => {
  console.log('onAdError Ad. -> '+JSON.stringify(info));
});
```