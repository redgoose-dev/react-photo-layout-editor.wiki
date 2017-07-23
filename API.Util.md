그 밖에 나머지 기능들을 사용하는 메서드들의 모음입니다.

> [API](https://github.com/RedgooseDev/react-photo-layout-editor#api) 섹션에서 `this._ple` 이름으로 인스턴스 변수를 만들어 접근할 수 있다는걸 참고하세요.

## toggleSide

사이드 패널을 열거나 닫습니다.

#### Arguments
- {Boolean} sw - 이 값을 이용해 열고 닫을 수 있지만 값이 없으면 토글링 됩니다.

#### Usage
```
this._ple.api.util.toggleSide(true); // open side
this._ple.api.util.toggleSide(false); // close side
this._ple.api.util.toggleSide(); // toggle side
```


## export

모든 설정값을 내보냅니다.

#### Arguments
- {Boolean} type (side,grid,preference,all) - 설정값을 내보낼 부분

#### Return
- {Object|Array} - `type`값에 따라 결과물이 달라집니다.


## import

모든 설정값을 가져옵니다.

...

## makeImage

이미지를 만듭니다.

```

```