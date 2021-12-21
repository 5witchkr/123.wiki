Welcome to the 123 wiki!
## 제목

* 리스트
* 리스트

> ????

```
S = list(input())
Q = []
A = []
for o in S:
    if o not in Q:
        Q.append(o)
    else:
        Q.append(0)
for _ in range(26):
    A.append(-1)
for i in Q:
    if i != 0:
        In = Q.index(i)
        w = ord(i) - 97
        A[w] = (A[w] + (In+1))
print(*A, sep=' ')
```
