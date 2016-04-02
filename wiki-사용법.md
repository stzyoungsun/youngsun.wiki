# github wiki Markdown

# h1 제목
```html
# <h1> 제목
```

## h2 제목
```html
## <h2> 제목
```

### h3 제목
```html
### <h3> 제목
```
---
**강조(bold)** : `**강조(bold)**`  
_기우림(italic)_ : `_기우림(italic)_`  
> 부가설명 : `> "부가설명"`  

* list 1
+ list 2
- list 3
```
리스트 * 또는 + 또는 -을 앞에 쓰면된다.
* list 1
+ list 2
- list 3
```
---
[github link](https://github.com/)
```
url 링크는 숨기고 대표하는 단어로 나타내고 싶을 때,
[대표 단어](url link)방식으로쓴다.

[github link](https://github.com/)
```

<https://github.com/>
```
url 링크 자체를 넣고 싶을 때 < url >로 감싸준다.
<https://github.com/>
```
---
|표1|표2|표3|
|---|---|---|
|apple|banana|cherry|
|red|green|blue|
|car|bus|train|

```
표를 넣고 싶을 때는 아래와 같은 포맷으로 표를 그려준다.
만약 표를 그릴때 사용하는 |을 문자로 쓰고 싶은 경우 \| 이렇게 쓰면된다.
참고로 여기서 쓰는 모든 규칙을 문자그대로 쓰고 싶으면 \* 이런식으로 쓰면된다.

|표1|표2|표3|
|---|---|---|
|apple|banana|cherry|
|red|green|blue|
|car|bus|train|
```
---
```c
#include <stdio.h>
int main (void){
  printf("github\n");
}
```
`scanf("%s",&input)`

```
코드를 쓰고 싶으면, 아래 코드에서 \를 제외하고 사용하면 된다.
c대신 출력하고 싶은 언어를 쓴다, 예를들어 java, javascript, python..등이 될 수 있다.
꼭 쓰지 않아도 된다.. 알아서 출력해준다.
한 줄로 출력하고 싶으면 `scanf("%s",&input)` 과 같이 ` 를 앞뒤로 하나만 쓰도록 한다.

```c
#include <stdio.h>
int main (void){
  printf("github\n");
}
\```

```

---

![github](http://www.microej.com/wp-content/uploads/2015/05/github.png)

```
이미지를 넣는 방법은 아래와 같다.
[text] <- 이 부분에 들어가는 부분은 이미지가 로드되지 않았을 때 출력해주는 것이다.

![github](http://www.microej.com/wp-content/uploads/2015/05/github.png)

로컬에 있는 파일을 올릴 수는 없고, 인터넷상에 존재하는 이미지만 보여줄 수 있다..

```

---

```
---
***
을 연속으로 쓰면 한 줄이 그어진다.
```