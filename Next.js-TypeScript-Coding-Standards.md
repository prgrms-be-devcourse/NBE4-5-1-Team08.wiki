# 📌 Next.js TypeScript Coding Standards

## ✨ 1. 기본 원칙
- **가독성 최우선**
- **특별한 이유가 없는 경우 ESLint 및 Prettier 자동 서식 준수**
- **특별한 이유가 없는 경우 TypeScript 컴파일러 경고 제거**
- **불필요한 `any` 사용 금지 및 타입 명확화**

---

## 🏷 2. 네이밍 규칙
### 🔹 파일 및 폴더명 (kebab-case, PascalCase)
- 페이지(`pages/`) 내부 파일 및 일반 폴더는 **케밥 케이스(kebab-case)** 사용  
- React 컴포넌트(`components/`) 및 Hook(`hooks/`)은 **파스칼 케이스(PascalCase)** 사용  
```plaintext
// ✅ 올바른 예시
/pages/home.tsx
/pages/about-us.tsx
/components/Button.tsx
/hooks/useAuth.ts
```

### 🔹 변수 및 함수 (camelCase)
- 변수 및 함수는 **카멜 케이스(camelCase)** 사용  
```typescript
// ✅ 올바른 예시
const userName = "John";
const fetchUserData = () => { ... };
```

### 🔹 타입 및 인터페이스 (PascalCase)
- 타입 및 인터페이스는 **파스칼 케이스(PascalCase)** 사용  

### 🔹 상수 (UPPER_SNAKE_CASE)
- 상수는 **대문자 스네이크 케이스(UPPER_SNAKE_CASE)** 사용  
```typescript
// ✅ 올바른 예시
const API_URL = "https://api.example.com";
const MAX_RETRY_COUNT = 3;
```

---

## 🎨 3. 코드 스타일
### 🔹 function 대신 화살표 함수 사용

```typescript
// ❌ 잘못된 예시
function fun(a: number, b: number): number{
  return a + b;
}

// ✅ 올바른 예시
const fun = (a: number, b: number): number => {
  return a + b;
};
```
### 🔹 interface, type 기준
- 객체 구조 정의 -> interface
- 확장 가능한 구조 (상속 필요한 경우) -> interface
- 유니온(|) 타입이 필요할 경우 -> type
- 여러 타입을 조합해야 경우 (&) -> type
- 함수 타입을 정의할 경우 -> type
