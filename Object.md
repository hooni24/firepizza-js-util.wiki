# Object Util
### new pull request is always welcome!😊

---

### 💬 deepClone(obj)

Returns a clone of `obj` using deep copy.<br>
Return value is perfectly different Object with `obj`.

`obj`를 깊은 복사해 새로운 객체를 반환한다.<br>
`obj`의 depth 관계없이 완벽하게 깊은복사된 객체를 반환한다.
<br><br>

### 💬 deepFreeze(obj)

Just freeze `obj`.<br>
After this process, `obj` is perfectly immutable Object.

객체를 불변객체로 만든다.<br>
내부 참조값도 바뀔 수 없게 된다.
<br><br>

### 💬 dig(obj = {default: 'invalid parameter'}, target = 'default')

Dig the `obj` and returns value of key `target`.

`obj`객체를 파고들어 `target`을 키로 갖는 값을 반환한다.

```javascript
const data =
    {
    a: {
        b: {
            c: 'cValue'
            }
        }
    }

dig(data, 'c'); // 'cValue'
dig(data, 'd'); // undefined
```
<br><br>