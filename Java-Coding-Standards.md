# 📌 Java Coding Standards

## ✨ 1. 기본 원칙
- **가독성 최우선**
- **특별한 이유가 없는 경우 IntelliJ IDEA 자동 서식 준수**
- **특별한 이유가 없는 경우 IntelliJ IDEA 경고 제거**

---

## 🏷 2. 네이밍 규칙
### 🔹 클래스 (PascalCase)
- 클래스명은 **파스칼 케이스(PascalCase)** 사용  
```java
// ✅ 올바른 예시
public class UserAccount { }
public class OrderService { }
```

### 🔹 변수 및 메서드 (camelCase)
- 변수 및 메서드는 **카멜 케이스(camelCase)** 사용  
- `@Value`를 사용한 프로퍼티 값도 **카멜 케이스** 적용  
```java
// ✅ 올바른 예시
private String userName;
public void processOrder() { }
```

### 🔹 축약어 (camelCase)
- 축약어도 **카멜 케이스** 적용  
```java
// ❌ 잘못된 예시
String HTTP;
String DTO;

// ✅ 올바른 예시
String Http;
String Dto;
```

### 🔹 상수 (UPPER_SNAKE_CASE)
- 상수는 **대문자 스네이크 케이스(UPPER_SNAKE_CASE)** 사용  
```java
// ✅ 올바른 예시
public static final int MAX_USER_COUNT = 100;
public static final String API_KEY = "1234";
```

### 🔹 패키지명 (소문자)
- 패키지명은 **전부 소문자** 사용  
```java
// ✅ 올바른 예시
com.example.service;
org.myproject.utils;
```

### 🔹 줄임말 사용 금지
- **논의된 경우를 제외하고 줄임말 사용 금지**  
```java
// ❌ 잘못된 예시
String msg;
String err;

// ✅ 올바른 예시
String message;
String error;
```

---

## 🎨 3. 코드 스타일
### 🔹 중괄호 `{}` 사용
- 단일 라인 조건문에도 **반드시 중괄호 `{}` 사용**  
```java
// ❌ 잘못된 예시
if (a == 0) return a;

// ✅ 올바른 예시
if (a == 0) {
    return a;
}
```
