# Browser Util
### new pull request is always welcome!😊

---

### 💬 isBottomVisible()

Returns bottom of document is visible.

화면 밑바닥이 보이는지 여부를 반환한다.
<br><br>

### 💬 isMobile()

Returns is browser mobile device

모바일기기인지 여부를 반환한다.
<br><br>

### 💬 elementIsVisibleInViewport(el, partiallyVisible = false)

Returns is element `el` is visible in viewport.<br>
Basically, it judges fully-visible or not.<br>
If `partiallyVisible` is `true`, judges partially-visible or not.<br>`
* `el` can be a javascript DOM Element or jQuery DOM Object

엘리먼트 `el`이 현재 뷰포트에 보이는지 여부<br>
기본적으로 엘리먼트가 완전하게 다 보여야 true를 반환한다.<br>
만약 `partiallyVisible`을 `true`로 주는 경우 부분이 보이는 경우도 true반환.<br>
- `el`은 자바스크립트 DOM엘리먼트 이거나, jQuery객체일 수 있다.
<br><br>

### 💬 smoothScroll (selector)

Move to `selector` Element smoothly.
- `selector` should be css selector String. ex) #a .a div ...

해당 `selector`로 선택되는 엘리먼트까지 부드럽게 이동시킨다.
- `selector`는 string 선택자여야 한다. ex) #a .a div ...
<br><br>

### 💬 UUIDGeneratorBrowser()

Generate UUID.

UUID를 생성한다.
<br><br>