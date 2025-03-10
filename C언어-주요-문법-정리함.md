C 언어는 고전적인 시스템 프로그래밍 언어로, 효율성과 낮은 수준의 하드웨어 접근이 특징입니다. C 언어의 주요 문법을 아래와 같이 정리할 수 있습니다:

### 1. **기본 구조 (Basic Structure)**

C 프로그램의 기본 구조는 다음과 같습니다:

```c
#include <stdio.h>  // 헤더 파일 포함

int main() {
    // 프로그램 시작 지점
    printf("Hello, World!\n");  // 출력 함수
    return 0;  // 프로그램 종료
}
```

- `#include <stdio.h>`: 표준 입출력 함수가 포함된 헤더 파일을 포함
- `int main()`: C 프로그램의 시작점. 모든 프로그램은 `main` 함수에서 시작
- `printf`: 화면에 출력을 담당하는 함수
- `return 0`: 프로그램을 종료하며, 0은 성공적인 종료를 나타냄

### 2. **변수와 데이터 타입 (Variables and Data Types)**

C에서 변수는 미리 선언해야 하며, 데이터 타입에 맞춰 선언해야 합니다.

- **정수형 (Integer types)**: `int`, `short`, `long`, `long long`
- **실수형 (Floating point types)**: `float`, `double`, `long double`
- **문자형 (Character type)**: `char`
- **불리언형 (Boolean type)**: `bool` (C99 이후 추가, `stdbool.h` 헤더 필요)

```c
int num = 10;  // 정수형 변수 선언
float pi = 3.14;  // 실수형 변수 선언
char letter = 'A';  // 문자형 변수 선언
```

### 3. **입력과 출력 (Input and Output)**

- **출력**: `printf` 함수 사용
- **입력**: `scanf` 함수 사용

```c
int num;
printf("Enter a number: ");
scanf("%d", &num);  // 사용자 입력 받기
printf("You entered: %d\n", num);  // 입력한 값 출력
```

### 4. **조건문 (Conditionals)**

- `if`, `else if`, `else` 구문을 사용해 조건을 처리합니다.

```c
int num = 10;

if (num > 0) {
    printf("Positive number\n");
} else if (num == 0) {
    printf("Zero\n");
} else {
    printf("Negative number\n");
}
```

- **`switch` 문**: 특정 값에 대해 여러 가지 분기 처리를 할 때 사용

```c
switch (num) {
    case 1:
        printf("One\n");
        break;
    case 2:
        printf("Two\n");
        break;
    default:
        printf("Other\n");
}
```

### 5. **반복문 (Loops)**

- `for` 문: 반복 횟수가 정해져 있을 때 사용

```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```

- `while` 문: 반복 조건이 참일 동안 반복

```c
int i = 0;
while (i < 5) {
    printf("%d\n", i);
    i++;
}
```

- `do-while` 문: 최소한 한 번은 실행되는 반복문

```c
int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i < 5);
```

### 6. **배열 (Arrays)**

배열은 같은 데이터 타입의 여러 값을 저장하는 변수입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};  // 배열 선언 및 초기화
printf("%d\n", arr[0]);  // 배열의 첫 번째 값 출력
```

### 7. **함수 (Functions)**

함수는 코드의 재사용을 위해 사용되며, `return`을 사용하여 값을 반환합니다.

```c
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);
    printf("Sum: %d\n", result);
    return 0;
}
```

- 함수의 선언과 정의가 필요합니다. `main` 함수와 동일하게 `int` 또는 `void`를 반환할 수 있습니다.

### 8. **포인터 (Pointers)**

포인터는 변수의 메모리 주소를 저장하는 변수입니다. 이를 통해 메모리 직접 접근이 가능합니다.

```c
int num = 10;
int *ptr = &num;  // num의 주소를 ptr에 저장
printf("Value: %d\n", *ptr);  // 포인터가 가리키는 값 출력
```

### 9. **구조체 (Structures)**

구조체는 여러 타입의 데이터를 하나의 단위로 묶을 수 있는 자료형입니다.

```c
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"Alice", 30};
    printf("Name: %s, Age: %d\n", p1.name, p1.age);
    return 0;
}
```

### 10. **메모리 관리 (Memory Management)**

C에서는 동적 메모리 할당을 위해 `malloc`, `calloc`, `free` 등을 사용합니다.

```c
int *ptr = (int*) malloc(sizeof(int) * 5);  // 5개의 정수를 위한 메모리 할당
if (ptr != NULL) {
    ptr[0] = 10;
    free(ptr);  // 메모리 해제
}
```

### 11. **파일 입출력 (File I/O)**

파일을 열고, 읽고, 쓰는 기본적인 방법은 `fopen`, `fread`, `fwrite`, `fclose` 함수 등을 사용합니다.

```c
FILE *fp = fopen("example.txt", "w");
if (fp != NULL) {
    fprintf(fp, "Hello, file!\n");
    fclose(fp);
}
```

---

이 외에도 많은 기능과 문법이 존재하지만, 위에 나열된 주요 개념들이 C 언어의 핵심적인 문법들입니다. C 언어를 잘 이해하려면 각 문법을 직접 실습하며 익히는 것이 중요합니다!