# 웹 브라우저와 JavaScript
## 웹 브라우저 위에서 동작하는 기술은 크게 세가지 종류.
- **HTML** : **정적(static)** 정보 표현
- **CSS** : 정보를 **꾸밈**
- **JavaScript** : HTML을 **동적(dynamic)** 제어

## 위 세가지가 유기적으로 결합하여 웹을 만든다.

# HTML에서 JavaScript 로드하기
## HTML에서 JavaScript를 로드하는 방법은 크게 세가지 종류.
- **inline**
  - <bla bla... 'onclick'="bla bla..">
- **<script>** 내부에 정의
  - <script> bla bla... </script>
- **외부 파일로 분리**
  - <script src="~~.js"></script>
  - (아주 간단한 프로젝트가 아닌 이상 이 방법이 대부분의 경우 가장 좋은 방법일 것 같다)
  - (html과 js파일의 결합도를 낮추고, js의 재사용성을 높일 수 있다)
  - (브라우저 캐시로 인해 같은 내용-외부파일로 분리하지 않는 경우 html 안에서 중복되어 표현된 내용-을 중복 로드하지 않아 로드 속도도 현저히 빨라질 것이다)

## Script 태그를 어디에 위치시키는 게 좋을까?
- <script>태그는 head보다는 **body가 끝나는 지점에 위치시키는 것이 바람직**함.
- <script>보다 아래에서 정의되는 Element(html 요소)에 대해서는 브라우저가 head까지만 읽었을 때, 이를 알 수 없기 때문.
- **window.onload = function() {}** 함수는, 브라우저의 모든 Element에 대한 로드가 끝나서 페이지가 완성 되었을 때 브라우저에 의해 호출되는 함수. 즉, window.onload에서 script를 실행하면 모든 요소를 알고 있는 상태에서 실행할 수 있게된다.
- <script>를 body의 마지막에 위치시키면 성능면에서도 향상이 있다.(브라우저는 <script>를 만나면 이를 다 해석할 때까지 기다린다. 즉, 렌더링이 지연된다. 하지만 body가 끝나는 지점에 위치하면 body요소에 대해 렌더링이 끝난 후에 script를 로드하기 때문이다)

