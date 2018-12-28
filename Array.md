
# Array Util
### new pull request is always welcome!😊

---

### 💬 reverseForEach(array, callback)

Iterate `array` reversed and invoke `callback`

`array`를 거꾸로 돌며 `callback`으로 넘어온 함수를 실행한다.
<br><br>

### 💬 intersection(a, b, fn = item=>item)

Returns Intersection of `a` and `b`.<br>
If `fn` exists, then returns result of fn. In that case, result element came from `a`.

`a`와 `b`의 교집합 배열을 반환한다. 3번째 인자로 함수식`fn`이 넘어오는 경우 해당 함수 실행결과의 교집합 배열을 반환한다. 이때 반환되는 배열의 요소는 `a`의 요소로 이루어진다.
<br><br>

### 💬 getOrderType(arr)

Returns order type of array `arr`.<br>
Ascending : 1, Descending: -1, Disorder : 0

배열 `arr`의 정렬여부를 반환한다.<br>
오름차순 : 1, 내림차순 : -1, 정렬안됨 : 0