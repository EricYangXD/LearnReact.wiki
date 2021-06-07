# 小程序 Taro

## 获取授权

```js
Taro.getSetting({
      success(res) {
        if (!res.authSetting['scope.userInfo']) {
          Taro.authorize({
            scope: 'scope.userInfo',
            success() {
              console.log('getSetting', res);
            },
          });
        } else {
          // 必须是在用户已经授权的情况下调用
          Taro.getUserInfo({
            success(result) {
              console.log('getUserInfo', result);
              const userInfo = result.userInfo;
              setUserInfo({ ...userInfo });
              Taro.navigateTo({ url: '/pages/index/index' });
            },
          });
        }
      },
      fail(err) {
        Taro.showToast({
          title: `获取用户信息失败，请授权 ${err}`,
          icon: 'none',
          duration: 2000,
        });
      },
    });
```


## 获取用户信息

```js
    Taro.getSetting({
      success(res) {
        if (!res.authSetting['scope.writePhotosAlbum']) {
          Taro.authorize({
            scope: 'scope.writePhotosAlbum',
            success() {
              console.log('writePhotosAlbum', res);
            },
          });
        } else {
          // 必须是在用户已经授权的情况下调用
          // TODO save picture
          save2album();
        }
      },
      fail(err) {
        Taro.showToast({
          title: `获取用户信息失败，请授权 ${err}`,
          icon: 'none',
          duration: 2000,
        });
      },
    });

```

## 绘制Canvas

- 使用Painter

```js
<Painter
  palette={palette}
  onImgOK={onImgOK}
  onImgErr={onImgErr}
  customStyle="position:fixed; top:-9999rpx;"
  />

  /**
   * 保存图片到本地相册
   */
  const save2album = () => {
    if (filePath !== '') {
      Taro.saveImageToPhotosAlbum({
        filePath,
        success(res) {
          Taro.showModal({
            title: '图片保存成功',
            content: '图片成功保存到相册了，快去发朋友圈吧~',
            showCancel: false,
            confirmText: '确认',
          });
        },
        fail(err) {
          Taro.showModal({
            title: '图片保存失败',
            content: '请重新尝试!',
            showCancel: false,
            confirmText: '确认',
          });
        },
      });
    } else {
      Taro.showToast({
        title: '获取图片地址失败',
        duration: 2000,
      });
    }
  };
  /**
   * Painter绘制canvas成功后的回调
   */
  const onImgOK = (e) => {
    setFilePath(e.path);
  };
  /**
   * Painter绘制canvas失败后的回调
   */
  const onImgErr = (e) => {
    Taro.showToast({
      title: '生成图片失败',
      duration: 2000,
    });
  };
```

## Taro 保存图片

```js
  const saveCard = async () => {
    // 将Canvas图片内容导出指定大小的图片
    const res = await Taro.canvasToTempFilePath({
      x: 0,
      y: 0,
      width: 750,
      height: 1980,
      destWidth: 750,
      destHeight: 1980,
      canvasId: 'cardCanvas',
      fileType: 'png',
    });

    const saveRes = await Taro.saveImageToPhotosAlbum({
      filePath: res.tempFilePath,
    });

    if (saveRes.errMsg === 'saveImageToPhotosAlbum:ok') {
      Taro.showModal({
        title: '图片保存成功',
        content: '图片成功保存到相册了，快去发朋友圈吧~',
        showCancel: false,
        confirmText: '确认',
      });
    } else {
      Taro.showModal({
        title: '图片保存失败',
        content: '请重新尝试!',
        showCancel: false,
        confirmText: '确认',
      });
    }
  };
```
