This document explains integration lemma capacitor plugin in your capacitor application. It helps to monetise your app using lemma video ads.


## Sample app
```
cd capacitor-lemmasdk-demo

npm install  ..path Of lib

ionic build android

npx cap copy

npx cap update android

npx cap open android
```

## capacitor-lemmasdk 
  ## Create npm package
Go to capacitor-lemmasdk from downloaded folder on terminal.
```
cd capacitor-lemmasdk
```
Run below commands in given order
```
npm install
npm run build
npm pack
```
Above command will create npm package with name like `capacitor-lemmasdk-0.0.1.tgz`
## Install npm package
### Install capacitor-lemma plugin
```
npm install <path_to_capacitor-lemmasdk-0.0.1.tgz>
```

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
  pubId: '181',
  adUnitId: '5034',
  height: 60,
  bottomMargin:64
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
// Subscibe ad event Event Listener
LemmaSDK.addListener('onAdEvent', async (info: any) => {
  console.log('onAdEvent Ad. -> '+JSON.stringify(info));
});

// Subscibe error Event Listener
LemmaSDK.addListener('onAdError', async (info: any) => {
  console.log('onAdError Ad. -> '+JSON.stringify(info));
});
```