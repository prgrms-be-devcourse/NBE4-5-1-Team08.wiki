# 📌 Spring boot Java Coding Standards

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
###  🔹 CRUD method 명명 규칙
| 기능       | Controller 메서드명                      | Service 메서드명               | Repository 메서드명          |
|------------|---------------------------------|---------------------------|---------------------------|
| **Create** (POST) | `createUser(UserForm userForm)`     | `createUser(UserForm userForm)` | `save(User user)` *(JPA 기본)* |
| **Read (단일 조회)** (GET) | `getUserById(Long id)`       | `getUserById(Long id)`     | `findById(Long id)` *(JPA 기본)*  |
| **Read (목록 조회)** (GET) | `getUserList()`             | `getUserList()`           | `findAll()` *(JPA 기본)* |
| **Update** (PUT) | `updateUser(Long id, UserForm userForm)` | `updateUser(Long id, UserForm userForm)` | `save(User user)` *(JPA 기본, ID 존재 시 업데이트)* |
| **Delete** (DELETE) | `deleteUserById(Long id)`       | `deleteUserById(Long id)` | `deleteById(Long id)` *(JPA 기본)* |

✅ **일관성 유지:**
- Controller & Service → `get`, `create`, `update`, `delete`
- Repository → `find`, `save`, `deleteById`
- **DTO (UserDto) → 응답용, Form (UserForm) → 입력용**

###  🔹 HTTP URL 명명 규칙
- prefix 로 api 를 갖음 (프로젝트 레벨에서 설정 완료, controller 에서 설정할 필요 없음)
- 동사는 사용하지 않고 http method 를 활용
```java
// ❌ 잘못된 예시
/api/v1/order/create
/api/v1/order/delete

// ✅ 올바른 예시
(post) /api/v1/order
(delete) /api/v1/order
```
- 리소스는 항상 복수형 사용
```
// ❌ 잘못된 예시 (단수형 리소스)
GET /api/v1/user
POST /api/v1/order

// ✅ 올바른 예시 (복수형 리소스)
GET /api/v1/users
POST /api/v1/orders
```
- 비즈니스 로직이 들어간 **행위(Action)은 동사 포함 (approve, ban, login 등)
```
// ✅ 액션이 필요한 경우
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/orders/123/approve  // 주문 승인
POST /api/v1/users/456/ban  // 유저 차단
```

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
