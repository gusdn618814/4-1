# [Assignment 1] GCD 알고리즘 시간복잡도 분석 보고서

## 1. 분석 대상 코드 (my_math.c)
제출한 `my_math.c`의 `my_gcd_ll` 함수는 **유클리드 호제법(Euclidean Algorithm)**을 반복문(while)으로 구현하였습니다.

```c
long long my_gcd_ll(long long a, long long b)
{
    if (a < 0) a = llabs(a);
    if (b < 0) b = llabs(b);

    while (b != 0) {
        long long t = b;
        b = a % b;
        a = t;
    }
    return a;
}
