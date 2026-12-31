---
description: 3D Tiles 레이어의 건물 하나를 조회 및 설정하기 위한 API 입니다.
---

# JSTileBuilding

> 3D Tiles 레이어의 건물(feature) 하나를 다루는 오브젝트 입니다. [JSReal3D](jsreal3d.md)를 상속하며 같은 이름의 API를 사용합니다.
>
> 직접 생성하지 않고 [keyAtObject](../layer/jslayer.md#keyatobject-name-jsobject) 또는 [getSelectObject](../map/jsmap.md#getselectobject-setselectobject-object-jsobject)로 얻습니다.

* 지원버전 : `2.34.1+`

```javascript
// 건물 이름으로 얻기
var building = layer.keyAtObject("B001DS47263730_00.3ds");

// 선택한 건물 얻기
var selected = Module.getMap().getSelectObject();
```

> 건물을 구분하는 배치 테이블(b3dm)이 있는 데이터에서 사용할 수 있습니다. 구글 3D Tiles, 사진측량 메시, 점구름처럼 건물이 구분되지 않은 데이터는 지원하지 않습니다.
>
> 건물 이름은 [setTileFeatureIdentityKey](../layer/jslayer.md#gettilefeatureidentitykey-settilefeatureidentitykey-key-string)로 지정한 속성(기본값 "name")의 값입니다.
>
> 호출할 때마다 로드된 타일에서 건물을 찾습니다. LOD가 바뀌거나 타일이 다시 로드되어도 같은 오브젝트를 계속 사용할 수 있습니다.

## properties

| Name          | Type   | Description                                                        |
| :------------ | :----- | :----------------------------------------------------------------- |
| position      | [JSVector3D](../core/jsvector3d.md) | 건물의 중심 좌표(읽기 전용). 값을 대입하면 콘솔에 경고가 출력되고 이동하지 않습니다. |
| layer         | string | 건물이 포함된 레이어 이름(읽기 전용).                              |
| modelFileName | string | 건물 이름(읽기 전용).                                              |

## Function

### getId() → string

> 건물 키를 반환합니다.
>
> 건물 키는 `3DT|레이어 이름|N|건물 이름` 형식이며, 레이어 API의 객체 고유 명칭 자리에 사용할 수 있습니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

-   Return
    -   string: 건물 키.

{% endtab %}
{% tab title="Template" %}

```javascript
var strKey = building.getId();
```

{% endtab %}
{% endtabs %}

### getName() → string

> 건물 이름을 반환합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

-   Return
    -   string: 건물 이름. 이름이 없는 건물은 "".

{% endtab %}
{% tab title="Template" %}

```javascript
var name = building.getName();
```

{% endtab %}
{% endtabs %}

### getLayerName() → string

> 건물이 포함된 레이어 이름을 반환합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

-   Return
    -   string: 레이어 이름.

{% endtab %}
{% tab title="Template" %}

```javascript
var layerName = building.getLayerName();
```

{% endtab %}
{% endtabs %}

### getProperty(name) → string

> 배치 테이블에 저장된 건물 속성 값을 반환합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | string | 속성 이름. |

-   Return
    -   string: 속성 값.
    -   null: 반환 실패.
    -   실패 조건
        -   건물이 로드되지 않은 경우.
        -   해당 이름의 속성이 없는 경우.

{% endtab %}
{% tab title="Template" %}

```javascript
var value = building.getProperty("name");
```

{% endtab %}
{% endtabs %}

### setFillColor(type, color) → boolean

> 건물의 색상을 설정합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | boolean | <p>true: 심플렌더링 설정.<br>false: 일반 렌더링 설정.</p> |
| color | [JSColor](../core/jscolor.md) | 색상값. 알파는 투명도입니다. |

-   Return
    -   true: 설정 성공.
    -   false: 설정 실패.
-   Note
    -   일반 렌더링에서는 텍스처에 색을 곱합니다. 흰색(255, 255, 255, 255)을 설정하면 원래 색으로 돌아갑니다.
    -   건물이 로드되지 않은 상태에서 설정해도 로드될 때 적용됩니다.

{% endtab %}
{% tab title="Template" %}

```javascript
building.setFillColor(false, new Module.JSColor(255, 255, 80, 0));
```

{% endtab %}
{% endtabs %}

### getFillColor() → [JSColor](../core/jscolor.md)

> 일반 렌더링에서 건물에 설정된 색상을 반환합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

-   Return
    -   [JSColor](../core/jscolor.md): 설정된 색상. 설정하지 않았거나 건물이 로드되지 않은 경우 흰색.

{% endtab %}
{% tab title="Template" %}

```javascript
var color = building.getFillColor();
```

{% endtab %}
{% endtabs %}

### getPosition() → [JSVector3D](../core/jsvector3d.md)

> 건물의 중심 좌표(경도, 위도)와 그 지점의 지형 고도를 반환합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

-   Return
    -   [JSVector3D](../core/jsvector3d.md): 건물 좌표.

{% endtab %}
{% tab title="Template" %}

```javascript
var position = building.getPosition();
```

{% endtab %}
{% endtabs %}

### getCenter() → [JSVector3D](../core/jsvector3d.md)

> 건물의 중심 좌표(경도, 위도, 고도)를 반환합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

-   Return
    -   [JSVector3D](../core/jsvector3d.md): 건물 중심 좌표.

{% endtab %}
{% tab title="Template" %}

```javascript
var center = building.getCenter();
```

{% endtab %}
{% endtabs %}

### getHeight() → number

> 건물의 높이값(in meter)을 반환합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

-   Return
    -   number : 건물 높이. 건물이 로드되지 않은 경우 -1.

{% endtab %}
{% tab title="Template" %}

```javascript
var height = building.getHeight();
```

{% endtab %}
{% endtabs %}

### cutObjectHeight(height) → void

> 건물 바닥에서 지정한 높이를 기준으로 윗부분을 자르도록 설정합니다.
>
> [setReal3dCutUse](../layer/jslayer.md#setreal3dcutuse-objectkey-use-boolean)를 true로 설정하면 화면에 적용됩니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

| Name | Type | Description |
| ---- | ---- | ----------- |
| height | number | 건물 바닥에서의 절단 높이(meters 단위). |

-   Return
    -   없음(void). 건물이 로드되지 않은 경우 아무 동작도 하지 않습니다.

{% endtab %}
{% tab title="Template" %}

```javascript
building.cutObjectHeight(10);
layer.setReal3dCutUse(building.getId(), true);
```

{% endtab %}
{% endtabs %}

### cutObjectHeightAlpha(alpha) → void

> [cutObjectHeight()](jstilebuilding.md#cutobjectheight-height-void)로 잘린 윗부분의 투명도(alpha)를 설정합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

| Name | Type | Description |
| ---- | ---- | ----------- |
| alpha | number | 투명도 값. 0이면 윗부분을 지우고, 1 이상이면 자르지 않고 단면선만 표시합니다. 기본값은 0.3 입니다. |

-   Return
    -   없음(void).

{% endtab %}
{% tab title="Template" %}

```javascript
building.cutObjectHeightAlpha(0.3);
```

{% endtab %}
{% endtabs %}

### getFloorSliceEdge(height) → object

> 지정한 높이에서 건물을 수평으로 자른 단면의 외곽선(edge) 좌표를 계산하여 반환합니다.
>
> 반환 형식은 [JSReal3D.getFloorSliceEdge](jsreal3d.md#getfloorsliceedge-height-object)와 같습니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

| Name | Type | Description |
| ---- | ---- | ----------- |
| height | number | 건물 바닥에서 단면까지의 높이(meters 단위). |

-   Return
    -   object: 반환 성공.
        -   header: 단면의 경위도 범위(minLon, minLat, maxLon, maxLat), cutHeight, location( {lon, lat, alt} ), elevation( {min, max} ).
        -   edge: 선분 목록. 각 항목은 `[lon, lat, alt, lon, lat, alt]` 형태의 배열입니다.
    -   null: 반환 실패.
    -   실패 조건
        -   건물이 로드되지 않은 경우.
        -   height가 건물 높이를 벗어난 경우.

{% endtab %}
{% tab title="Template" %}

```javascript
var result = building.getFloorSliceEdge(10);
if (result) {
	console.log(result.header.cutHeight, result.edge);
}
```

{% endtab %}
{% endtabs %}

### getOutterVector(alt, heading, extendDist) → object

> 건물 중심에서 지정한 높이와 방위각 방향으로 진행했을 때 외벽과 만나는 지점, 그 지점의 법선(normal), 법선 방향으로 연장한 지점을 반환합니다.
>
> 반환 형식은 [JSReal3D.getOutterVector](jsreal3d.md#getouttervector-alt-heading-extenddist-object)와 같습니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

| Name | Type | Description |
| ---- | ---- | ----------- |
| alt | number | 건물 바닥에서의 높이(meters 단위). |
| heading | number | 진행 방향(방위각). |
| extendDist | number | 벽면 교차 지점에서 법선 방향으로 연장할 거리. |

-   Return
    -   object: 반환 성공.
        -   wallpos: 외벽과 만나는 지점의 좌표( {lon, lat, alt} ).
        -   normal: 교차 지점의 법선 벡터( {x, y, z} ).
        -   realpos: wallpos에서 법선 방향으로 extendDist 만큼 연장한 지점의 좌표( {lon, lat, alt} ).
    -   null: 반환 실패.
    -   실패 조건
        -   건물이 로드되지 않은 경우.
        -   외벽과의 교차점을 찾지 못한 경우.

{% endtab %}
{% tab title="Template" %}

```javascript
var result = building.getOutterVector(10, 90, 5);
if (result) {
	console.log(result.wallpos, result.normal, result.realpos);
}
```

{% endtab %}
{% endtabs %}

## Getter / Setter

### getVisible(), setVisible(visible) → boolean

> 건물의 가시화 유무를 설정합니다.

* 지원버전 : `2.34.1+`

{% tabs %}
{% tab title="Information" %}

| Name | Type | Description |
| ---- | ---- | ----------- |
| visible | boolean | <p>true: 건물 가시화.<br>false: 건물 비가시화.</p> |

-   Return
    -   true: 건물 가시화 상태.
    -   false: 건물 비가시화 상태 또는 건물이 로드되지 않은 경우.
-   Note
    -   [setTileFeatureHidden](../layer/jslayer.md#settilefeaturehidden-parameter-boolean)으로 숨긴 건물은 true를 설정해도 표시되지 않습니다.

{% endtab %}
{% tab title="Template" %}

```javascript
building.setVisible(false);
console.log(building.getVisible());
```

{% endtab %}
{% endtabs %}

## 지원하지 않는 API

> 건물이 타일 메시의 일부이므로 [JSReal3D](jsreal3d.md)의 아래 API는 사용할 수 없습니다.

| API                                                                                   | 대체 방법                                                                                   |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| setScale, setFileMesh, createBuilding, dividFaceByTriangleCount, setData, setTextureData | [extractTileFeature](../layer/jslayer.md#extracttilefeature-parameter-jspolygon)로 추출한 객체를 편집하고 원본 건물은 숨깁니다. |
| setShaderType                                                                         | [setShaderReal3D](../layer/jslayer.md#setshaderreal3d-shadertype-boolean)로 레이어 전체에 적용합니다. |
| setProperty                                                                           | 속성은 데이터에 저장되어 있어 변경할 수 없습니다. 건물 키를 기준으로 별도 관리합니다.         |
