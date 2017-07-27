이미지를 영역을 크롭하거나 리사이즈하는 부분에 대한 API입니다.

> [API](https://github.com/RedgooseDev/react-photo-layout-editor#api) 섹션에서 `this._ple` 이름으로 인스턴스 변수를 만들어 접근할 수 있다는걸 참고하세요.


## open

open image cropper

* param {Number} key

### Usage
```
this._ple.api.cropper.open(0);
```


## close

`cropper` 컴포넌트를 닫고, 변경된 이미지를 `grid`로 보냅니다.

* @param {Number} key
* @param {String} position
* @param {String} size

```
this._ple.api.cropper.close(0, '50% 50%', 'cover');
```