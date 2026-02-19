# 🍪 스낵박스 쇼핑몰 - 개발 스토리보드 v2.0

> **최종 업데이트:** 2024년 2월 12일  
> **버전:** 2.0 (UX 개선 및 버튼 색상 변경 반영)  
> **범위:** 메인 페이지 ~ 결과 화면 (결제 페이지 제외)

---

## 📋 프로젝트 개요
사용자가 원하는 금액을 입력하면 자동으로 해당 금액에 맞는 과자 박스를 구성해주는 맞춤형 쇼핑몰

**핵심 가치:**
- 예산 기반 자동 상품 조합
- 실시간 할인 시스템 (입력 금액 고정, 차액 할인)
- 상품 제외/고정/수량 조절로 맞춤화
- 직관적이고 재미있는 UX

---

## 🎯 핵심 기능 요구사항

### 1. 메인 페이지 (예산 설정 & 스낵박스 생성)

#### 1.1 예산 입력 섹션
**화면 구성:**
```
┌─────────────────────────────────────┐
│  💰 원하시는 금액을 입력하세요        │
│  ┌──────────────┐                    │
│  │   50,000     │ 원                 │
│  └──────────────┘                    │
│                                       │
│  [1만원] [3만원] [5만원] [10만원] [20만원] │
└─────────────────────────────────────┘
```

**기능:**
- 사용자가 원하는 금액 직접 입력 (최소 1,000원)
- 빠른 선택 버튼 (1만원, 3만원, 5만원, 10만원, 20만원)
- 숫자만 입력 가능하도록 검증
- 실시간 입력 검증 (1,000원 미만 시 에러)

**개발 사항:**
```javascript
<input type="number" 
       id="budget" 
       placeholder="예: 50000" 
       value="50000" 
       min="1000">

function setBudget(amount) {
    document.getElementById('budget').value = amount;
}
```

**CSS 요구사항:**
- Input: 우측 정렬, 1.5em 폰트, 보라색 테두리 (focus 시)
- 버튼: 5열 그리드, hover 시 보라색 배경

---

#### 1.2 맛 선택 필터 (선택 사항)
**화면 구성:**
```
┌─────────────────────────────────────┐
│  🍬 원하시는 맛을 선택하세요          │
│     (복수 선택 가능)            ▼    │
│  ─────────────────────────────────  │
│  [접혀있음 - 기본 상태]              │
│                                       │
│  클릭하면 펼쳐짐:                     │
│  ┌───────┐ ┌───────┐ ┌───────┐      │
│  │🎨 전체│ │🍫 초콜릿│ │🍬 캔디 │      │
│  └───────┘ └───────┘ └───────┘      │
│  ┌───────┐ ┌───────┐ ┌───────┐      │
│  │🍓 딸기│ │🥛 우유 │ │🍊 과일 │      │
│  └───────┘ └───────┘ └───────┘      │
│  ... (총 15가지)                     │
│                                       │
│  15가지 맛으로 분류되어 있습니다      │
└─────────────────────────────────────┘
```

**기능:**
- **기본 상태: 접혀있음** (v2.0 개선사항)
- 헤더 클릭 시 펼쳐짐/접힘
- 다중 선택 가능
- "전체" 선택 시 다른 모든 선택 해제
- 개별 맛 선택 시 "전체" 자동 해제
- 선택된 맛은 강조 표시 (보라색 배경, 흰색 글자)
- 각 맛 옆에 상품 개수 표시 (예: "🍫 초콜릿 (87)")

**개발 사항:**
```javascript
function toggleTasteFilter() {
    const content = document.getElementById('tasteFilterContent');
    const icon = document.getElementById('tasteFilterIcon');
    
    if (content.classList.contains('open')) {
        content.classList.remove('open');
        icon.textContent = '▼';
    } else {
        content.classList.add('open');
        icon.textContent = '▲';
    }
}

function toggleTaste(element) {
    const isAll = element.dataset.taste === 'all';
    
    if (isAll) {
        // 전체 선택 시 다른 것 해제
        document.querySelectorAll('.taste-chip').forEach(chip => {
            chip.classList.remove('active');
        });
        element.classList.add('active');
    } else {
        // 개별 선택 시 전체 해제
        document.querySelector('.taste-chip[data-taste="all"]')
            .classList.remove('active');
        element.classList.toggle('active');
    }
}
```

**맛 아이콘 매핑:**
| 맛 | 아이콘 | 맛 | 아이콘 |
|---|---|---|---|
| 초콜릿/코코아 | 🍫 | 캔디/사탕 | 🍬 |
| 바닐라/크림 | 🍰 | 딸기 | 🍓 |
| 우유/밀크 | 🥛 | 과일맛 | 🍊 |
| 치즈 | 🧀 | 견과류 | 🥜 |
| 커피 | ☕ | 요거트 | 🥛 |
| 민트 | 🌿 | 꿀/메이플 | 🍯 |
| 매운맛 | 🌶️ | 짠맛 | 🧂 |
| 옥수수 | 🌽 | 바베큐 | 🍖 |
| 양파 | 🧅 | 김/해초 | 🌊 |
| 새우 | 🦐 | 버터 | 🧈 |

---

#### 1.3 스낵박스 생성 버튼
**화면 구성:**
```
┌─────────────────────────────────────┐
│     🎁 스낵박스 만들기                │
│   (보라색 그라데이션 버튼)            │
└─────────────────────────────────────┘
```

**기능:**
- 버튼 클릭 시 입력된 금액과 선택된 맛을 기반으로 스낵박스 자동 생성
- 입력 검증 (1,000원 미만 시 alert)
- 결과 영역으로 자동 스크롤

**디자인 (v2.0 개선):**
```css
.generate-btn {
    width: 100%;
    padding: 18px 45px;
    font-size: 1.4em;
    font-weight: bold;
    /* 🎨 v2.0 변경: 골드 → 보라색 그라데이션 */
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 15px;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.generate-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 6px 25px rgba(102, 126, 234, 0.6);
    background: linear-gradient(135deg, #5568d3 0%, #653a8b 100%);
}
```

**개발 사항:**
```javascript
function generateBox() {
    // 1. 입력 검증
    const budget = parseInt(document.getElementById('budget').value);
    if (!budget || budget < 1000) {
        alert('1,000원 이상의 금액을 입력해주세요!');
        return;
    }
    
    // 2. 현재 예산 저장 (v2.0 추가)
    currentBudget = budget;
    needsRegenerate = false;
    
    // 3. 선택된 맛 수집
    const selectedTastes = Array.from(
        document.querySelectorAll('.taste-chip.active')
    )
        .map(chip => chip.dataset.taste)
        .filter(taste => taste !== 'all');
    
    // 4. 알고리즘 실행 (다음 섹션 참조)
    // ...
}
```

---

### 2. 스낵박스 선택 알고리즘 (핵심 로직)

#### 2.1 알고리즘 요구사항
**목표:** 사용자가 입력한 금액과 최대한 가까운 금액으로 상품 조합 생성

**제약 조건:**
- 입력 금액의 +3% 범위 내에서 선택 가능
  - 예: 50,000원 입력 시 최대 51,500원까지 선택 가능
- 최종 결제 금액은 항상 입력한 금액으로 고정
- 차액은 "할인"으로 표시

**알고리즘 흐름:**
```
1. 사용자 입력 금액 = budget
2. 최대 허용 금액 = budget × 1.03
3. 필터링:
   - 제외된 상품 제거 (사용자가 ❌ 버튼 클릭한 상품)
   - 선택된 맛만 포함 (맛 선택한 경우)
4. 고정된 상품 먼저 추가:
   - 사용자가 📌 버튼으로 고정한 상품
   - 수량도 함께 고려 (예: 새우깡 3개)
   - ⚠️ v2.0: 고정 상품 총액이 예산 초과 시 경고
5. 나머지 상품 선택:
   - 랜덤 셔플
   - 가격대별 분류:
     * 저가 (3,000원 미만)
     * 중가 (3,000원 ~ 7,999원)
     * 고가 (8,000원 이상)
   - 선택 순서: 중가 → 저가 → 고가
   - 최대 허용 금액 내에서 순차적으로 추가
   - 입력 금액 도달 시 중단
6. 결과 반환:
   - 선택된 상품 목록
   - 정가 합계
   - 할인 금액
   - 최종 결제 금액 (= 입력 금액)
```

**의사 코드:**
```javascript
function generateBox() {
    // 1. 입력 검증
    const budget = parseInt(input);
    if (budget < 1000) return alert('최소 1,000원');
    
    // 2. v2.0: 예산 저장 및 플래그 초기화
    currentBudget = budget;
    needsRegenerate = false;
    
    // 3. 최대 예산 설정
    const maxBudget = budget * 1.03;
    
    // 4. 필터링
    let products = allProducts
        .filter(p => !excludedProducts.has(p.id))
        .filter(p => selectedTastes.length === 0 || 
                     selectedTastes.includes(p.taste));
    
    // 5. 고정 상품 추가
    const selected = [];
    let total = 0;
    
    pinnedProducts.forEach(productId => {
        const product = productsData.find(p => p.id === productId);
        const qty = productQuantities[productId] || 1;
        const price = product.price * qty;
        
        if (total + price <= maxBudget) {
            for (let i = 0; i < qty; i++) {
                selected.push(product);
            }
            total += price;
        }
    });
    
    // 6. 나머지 상품 선택
    const shuffled = shuffle(
        products.filter(p => !pinnedProducts.has(p.id))
    );
    
    const low = shuffled.filter(p => p.price < 3000);
    const mid = shuffled.filter(p => p.price >= 3000 && p.price < 8000);
    const high = shuffled.filter(p => p.price >= 8000);
    
    const sorted = [...mid, ...low, ...high];
    
    for (let product of sorted) {
        if (total + product.price <= maxBudget) {
            selected.push(product);
            total += product.price;
        }
        if (total >= budget) break;
    }
    
    // 7. 결과 렌더링
    renderResults(selected, total, budget);
}
```

---

### 3. 결과 화면

#### 3.1 결과 헤더
**화면 구성:**
```
┌─────────────────────────────────────────────────────┐
│  🎉 당신의 스낵박스        12종 (총 18개)             │
│                                                       │
│            [ 💳 결제하기 ]  ← 빨간색 그라데이션       │
└─────────────────────────────────────────────────────┘
```

**기능:**
- 선택된 상품 종류 수 표시 (예: 12종)
- 총 개수 표시 (수량 조절 반영, 예: 총 18개)
- **결제하기 버튼** (v2.0 색상 변경)

**결제하기 버튼 디자인 (v2.0):**
```css
.checkout-btn {
    padding: 18px 45px;
    font-size: 1.4em;
    font-weight: bold;
    /* 🎨 v2.0 변경: 골드 → 빨간색 그라데이션 */
    background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
    color: white;
    border: none;
    border-radius: 15px;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
}

.checkout-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 6px 25px rgba(255, 107, 107, 0.6);
    background: linear-gradient(135deg, #ff5252 0%, #d84a5e 100%);
}
```

**개발 사항:**
```javascript
// v2.0: 결제 전 검증 추가
function goToCheckout() {
    // 1. 수량 변경 후 재생성 확인
    if (needsRegenerate) {
        alert('⚠️ 수량을 변경하셨습니다.\n"다시 만들기" 버튼을 눌러 스낵박스를 재구성한 후 결제해주세요!');
        return;
    }
    
    // 2. 고정 상품 예산 초과 확인
    let pinnedTotal = 0;
    pinnedProducts.forEach(productId => {
        const product = productsData.find(p => p.id === productId);
        if (product) {
            const quantity = productQuantities[productId] || 1;
            pinnedTotal += product.price * quantity;
        }
    });
    
    if (pinnedTotal > currentBudget * 1.03) {
        alert(`⚠️ 예산 초과!\n\n고정된 상품의 총액이 예산을 초과했습니다.\n\n` +
              `고정 상품 총액: ${pinnedTotal.toLocaleString()}원\n` +
              `설정된 예산: ${currentBudget.toLocaleString()}원\n` +
              `허용 범위: ${(currentBudget * 1.03).toLocaleString()}원\n\n` +
              `수량을 조절하거나 일부 상품을 고정 해제한 후\n"다시 만들기"를 눌러주세요.`);
        return;
    }
    
    // 3. 결제 페이지로 이동
    // ... (localStorage 저장 및 리다이렉트)
}
```

---

#### 3.2 가격 정보
**화면 구성:**
```
┌─────────────────────────────────────┐
│  정가           50,440원             │
│  할인           -440원  [0.9% 할인]  │
│  ────────────────────────────────   │
│  결제 금액      50,000원             │
└─────────────────────────────────────┘
```

**기능:**
- **정가:** 선택된 상품들의 실제 가격 합계
- **할인:** 정가 - 입력 금액 (빨간색 표시)
- **할인율:** (할인 / 정가) × 100 (할인 배지에 표시)
- **결제 금액:** 사용자가 입력한 금액 (고정, 노란색 강조)

**개발 사항:**
```javascript
function renderResults(products, totalPrice, targetBudget) {
    const discountAmount = totalPrice - targetBudget;
    const discountPercent = ((discountAmount / totalPrice) * 100).toFixed(1);
    
    document.getElementById('originalPrice').textContent = 
        totalPrice.toLocaleString() + '원';
    document.getElementById('discountAmount').textContent = 
        '-' + discountAmount.toLocaleString() + '원';
    document.getElementById('finalPrice').textContent = 
        targetBudget.toLocaleString() + '원';
    
    if (discountAmount > 0) {
        document.getElementById('discountBadge').style.display = 'inline-block';
        document.getElementById('discountPercent').textContent = discountPercent;
    } else {
        document.getElementById('discountBadge').style.display = 'none';
    }
}
```

---

#### 3.3 상품 카드
**화면 구성:**
```
┌─────────────────────────┐
│         [📌] [❌]        │  ← 고정/제외 버튼
│                         │
│     [상품 이미지]        │  ← 클릭 시 상세 이미지 모달
│                         │
│  [스낵] [초콜릿]        │  ← 카테고리, 맛 태그
│  오레오 화이트크림       │  ← 상품명
│  132g                   │  ← 스펙
│  3,500원                │  ← 가격
│                         │
│  [ - ]  3  [ + ]        │  ← 수량 조절 (고정 시에만)
│  3 × 3,500원 = 10,500원 │  ← 소계 (수량 2개 이상일 때)
└─────────────────────────┘
```

**기능 상세:**

##### 3.3.1 고정 버튼 (📌)
**동작:**
- 클릭 시 해당 상품 고정
- 고정된 상품:
  - 노란색 테두리 (#ffd700)
  - 연한 노란색 배경 (#fffef0)
  - 골드 그림자 효과
  - "다시 만들기" 시 항상 포함됨
  - **수량 조절 UI 표시** (v2.0)
- 다시 클릭 시 고정 해제

**개발 사항:**
```javascript
function togglePin(productId) {
    const product = productsData.find(p => p.id === productId);
    if (!product) return;
    
    if (pinnedProducts.has(productId)) {
        pinnedProducts.delete(productId);
        delete productQuantities[productId];
        console.log('📌 해제:', product.name);
    } else {
        pinnedProducts.add(productId);
        productQuantities[productId] = 1;
        console.log('📌 고정:', product.name);
    }
    
    generateBox();
}
```

**CSS:**
```css
.product-card.pinned {
    border-color: #ffd700;
    background: #fffef0;
    box-shadow: 0 4px 15px rgba(255, 215, 0, 0.3);
}

.btn-pin {
    background: #ffd700;
}

.btn-pin.active {
    background: #ff9800;
    box-shadow: 0 0 10px rgba(255, 152, 0, 0.5);
}
```

---

##### 3.3.2 제외 버튼 (❌)
**동작:**
- 클릭 시 해당 상품 제외
- 페이드아웃 애니메이션으로 제거 (0.5초)
- "다시 만들기" 시 나오지 않음
- "필터 초기화" 전까지 유지

**개발 사항:**
```javascript
function excludeProduct(productId) {
    const product = productsData.find(p => p.id === productId);
    if (product) {
        excludedProducts.add(productId);
        console.log('❌ 제외:', product.name);
        
        const card = document.getElementById(`product-${productId}`);
        if (card) {
            card.style.transition = 'opacity 0.5s';
            card.style.opacity = '0';
            setTimeout(() => card.remove(), 500);
        }
    }
}
```

**CSS:**
```css
.product-card.excluded {
    opacity: 0.5;
    border-color: #e74c3c;
    background: #fff5f5;
}

.btn-exclude {
    background: #ff6b6b;
    color: white;
}

.btn-exclude:hover {
    background: #ff5252;
    transform: scale(1.1);
}
```

---

##### 3.3.3 상품 이미지
**동작:**
- 클릭 시 상세 이미지 모달 팝업
- 상세 이미지 (detailImage) 또는 기본 이미지 (image) 표시
- 이미지 로드 실패 시:
  - 플레이스홀더 표시
  - 브랜드명 첫 2글자 또는 🍪 아이콘

**개발 사항:**
```javascript
// 이미지 HTML 생성
let imageHtml = '';
if (product.image) {
    imageHtml = `
        <img src="${product.image}" 
             alt="${product.name}" 
             class="product-image"
             onclick="openModal('${product.detailImage || product.image}', 
                                '${product.name}', 
                                ${product.price})"
             onerror="this.style.display='none'; 
                      this.nextElementSibling.style.display='flex';">
        <div class="product-image-placeholder" style="display:none;">
            ${product.brand ? product.brand.substring(0, 2) : '🍪'}
        </div>
    `;
} else {
    imageHtml = `
        <div class="product-image-placeholder">
            ${product.brand ? product.brand.substring(0, 2) : '🍪'}
        </div>
    `;
}
```

**CSS:**
```css
.product-image {
    width: 100%;
    height: 200px;
    object-fit: contain;
    border-radius: 12px;
    margin-bottom: 12px;
    cursor: pointer;
    transition: transform 0.3s;
}

.product-image:hover {
    transform: scale(1.05);
}

.product-image-placeholder {
    width: 100%;
    height: 200px;
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    border-radius: 12px;
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3em;
    color: white;
}
```

---

##### 3.3.4 수량 조절 (v2.0 UX 개선)
**동작 (개선 전):**
- ❌ [ - ] 또는 [ + ] 클릭 시 **즉시 전체 스낵박스 재생성**
- ❌ 매번 다른 상품이 나타나 사용자 혼란

**동작 (v2.0 개선):**
```
1. [ - ] 버튼 클릭:
   ✅ 수량만 감소 (최소 1개)
   ✅ 소계만 업데이트
   ✅ 다른 상품은 변경 없음
   ⚠️ needsRegenerate = true 플래그 설정

2. [ + ] 버튼 클릭:
   ✅ 수량만 증가 (무제한, 단 예산 범위 내)
   ✅ 소계만 업데이트
   ✅ 다른 상품은 변경 없음
   ⚠️ needsRegenerate = true 플래그 설정

3. "다시 만들기" 버튼 클릭:
   ✅ 변경된 수량으로 스낵박스 재구성
   ✅ 고정 상품 N개 + 나머지 상품
   ✅ needsRegenerate = false 플래그 초기화

4. "결제하기" 버튼 클릭:
   ⚠️ needsRegenerate === true인 경우:
      → "수량 변경 후 다시 만들기를 해주세요" 알림
   ✅ needsRegenerate === false인 경우:
      → 결제 페이지로 이동
```

**개발 사항 (v2.0):**
```javascript
// 전역 변수
let needsRegenerate = false;

// 수량 변경 함수 (v2.0 개선)
function changeQuantity(productId, delta) {
    if (!pinnedProducts.has(productId)) return;
    
    const currentQty = productQuantities[productId] || 1;
    const newQty = Math.max(1, currentQty + delta);
    
    productQuantities[productId] = newQty;
    
    // 화면 업데이트 (수량 숫자만)
    const qtyDisplay = document.getElementById(`qty-${productId}`);
    if (qtyDisplay) {
        qtyDisplay.textContent = newQty;
    }
    
    // ⚠️ v2.0: 즉시 재생성하지 않고 플래그만 설정
    needsRegenerate = true;
    
    // 소계만 업데이트
    updateQuantitySubtotal(productId);
}

// v2.0 신규 함수: 소계만 업데이트
function updateQuantitySubtotal(productId) {
    const product = productsData.find(p => p.id === productId);
    if (!product) return;
    
    const quantity = productQuantities[productId] || 1;
    const card = document.getElementById(`product-${productId}`);
    if (!card) return;
    
    const subtotalEl = card.querySelector('.product-subtotal');
    const quantityControls = card.querySelector('.quantity-controls');
    
    if (quantity > 1) {
        const subtotal = quantity * product.price;
        if (subtotalEl) {
            subtotalEl.innerHTML = 
                `${quantity} × ${product.price.toLocaleString()}원 = ${subtotal.toLocaleString()}원`;
        } else {
            // 소계 엘리먼트가 없으면 생성
            const newSubtotal = document.createElement('div');
            newSubtotal.className = 'product-subtotal';
            newSubtotal.innerHTML = 
                `${quantity} × ${product.price.toLocaleString()}원 = ${subtotal.toLocaleString()}원`;
            quantityControls.insertAdjacentElement('afterend', newSubtotal);
        }
    } else {
        // 수량이 1이면 소계 제거
        if (subtotalEl) {
            subtotalEl.remove();
        }
    }
}
```

**HTML 구조:**
```html
<div class="quantity-controls">
    <button class="quantity-btn" onclick="changeQuantity('ENV000504', -1)">
        −
    </button>
    <div class="quantity-display" id="qty-ENV000504">3</div>
    <button class="quantity-btn" onclick="changeQuantity('ENV000504', 1)">
        +
    </button>
</div>
<!-- 수량이 2개 이상일 때만 소계 표시 -->
<div class="product-subtotal">
    3 × 3,500원 = 10,500원
</div>
```

**CSS:**
```css
.quantity-controls {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    margin-top: 10px;
    padding: 8px;
    background: #f8f9fa;
    border-radius: 8px;
}

.quantity-btn {
    width: 30px;
    height: 30px;
    border-radius: 50%;
    border: 2px solid #667eea;
    background: white;
    color: #667eea;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s;
}

.quantity-btn:hover {
    background: #667eea;
    color: white;
}

.quantity-display {
    min-width: 40px;
    text-align: center;
    font-weight: bold;
    font-size: 1.1em;
}

.product-subtotal {
    text-align: center;
    margin-top: 8px;
    color: #667eea;
    font-weight: bold;
    font-size: 0.9em;
}
```

---

##### 3.3.5 카테고리 & 맛 태그
**표시:**
- 카테고리: 파란색 배지 (예: "스낵", "젤리", "캔디")
- 맛: 보라색 배지 (예: "초콜릿", "딸기", "과일맛")

**CSS:**
```css
.product-category {
    display: inline-block;
    padding: 4px 10px;
    background: #e3f2fd;
    color: #1976d2;
    border-radius: 12px;
    font-size: 0.8em;
    margin-bottom: 8px;
}

.product-taste {
    display: inline-block;
    padding: 4px 10px;
    background: #f3e5f5;
    color: #7b1fa2;
    border-radius: 12px;
    font-size: 0.8em;
    margin-left: 5px;
}
```

---

#### 3.4 액션 버튼
**화면 구성:**
```
┌─────────────────────────────────────┐
│  [ 🔄 다시 만들기 ]  [ ⬆️ 처음으로 ]  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  ❌ 제외 | 📌 고정 | 수량 조절        │
│      [ 🔄 필터 초기화 ]              │
└─────────────────────────────────────┘
```

**기능:**

**🔄 다시 만들기:**
- 새로운 조합 생성 (고정/제외/수량 유지)
- v2.0: 변경된 수량으로 재구성
- needsRegenerate 플래그 초기화

**⬆️ 처음으로:**
- 페이지 최상단으로 부드럽게 스크롤
- smooth behavior 사용

**🔄 필터 초기화:**
- 모든 고정/제외 상품 초기화
- 모든 수량을 1로 리셋
- v2.0: needsRegenerate 플래그 초기화
- 즉시 새로운 스낵박스 생성

**개발 사항:**
```javascript
// 다시 만들기 (변경된 수량 반영)
// onclick="generateBox()" - 기존 함수 재사용

// 처음으로 스크롤
function scrollToTop() {
    window.scrollTo({ top: 0, behavior: 'smooth' });
}

// 필터 초기화 (v2.0)
function resetFilters() {
    excludedProducts.clear();
    pinnedProducts.clear();
    productQuantities = {};
    needsRegenerate = false;  // v2.0 추가
    console.log('🔄 필터 초기화');
    generateBox();
}
```

**CSS:**
```css
.action-buttons {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 20px;
}

.regenerate-btn {
    padding: 14px;
    font-size: 1em;
    font-weight: bold;
    color: white;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    transition: all 0.3s;
}

.scroll-top-btn {
    padding: 14px;
    font-size: 1em;
    font-weight: bold;
    color: white;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
    transition: all 0.3s;
}

.filter-controls {
    margin-top: 15px;
    padding: 15px;
    background: #f8f9fa;
    border-radius: 10px;
    text-align: center;
}

.reset-filters-btn {
    padding: 10px 20px;
    background: #ff6b6b;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
}
```

---

### 4. 상세 이미지 모달

**화면 구성:**
```
┌──────────────────────────────────────┐
│  ┌────────────────────────────┐      │
│  │            [×]             │      │
│  │                            │      │
│  │      [상세 이미지]          │      │
│  │                            │      │
│  │  오레오 화이트크림          │      │
│  │  3,500원                   │      │
│  └────────────────────────────┘      │
└──────────────────────────────────────┘
```

**기능:**
- 상품 이미지 클릭 시 팝업
- 상세 이미지 (detailImage) 표시
- 상품명, 가격 함께 표시
- [×] 버튼 클릭 시 닫힘
- 배경 클릭 시 닫힘
- ESC 키로도 닫힘

**개발 사항:**
```javascript
// 모달 열기
function openModal(imageUrl, productName, price) {
    const modal = document.getElementById('imageModal');
    const modalImage = document.getElementById('modalImage');
    const modalInfo = document.getElementById('modalInfo');
    
    modalImage.src = imageUrl;
    modalInfo.innerHTML = `
        <h3 style="margin: 10px 0;">${productName}</h3>
        <p style="font-size: 1.3em; color: #7c4dff; font-weight: bold;">
            ${price.toLocaleString()}원
        </p>
    `;
    modal.style.display = 'block';
}

// 모달 닫기
function closeModal() {
    document.getElementById('imageModal').style.display = 'none';
}

// ESC 키로 닫기
document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape') {
        closeModal();
    }
});
```

**HTML 구조:**
```html
<div id="imageModal" onclick="closeModal()">
    <div class="modal-content" onclick="event.stopPropagation()">
        <span class="close-modal" onclick="closeModal()">&times;</span>
        <div id="modalInfo"></div>
        <img id="modalImage" src="" alt="상품 상세 이미지">
    </div>
</div>
```

**CSS:**
```css
#imageModal {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.9);
    z-index: 1000;
    padding: 20px;
}

.modal-content {
    position: relative;
    max-width: 800px;
    margin: 50px auto;
    background: white;
    border-radius: 20px;
    padding: 20px;
}

.close-modal {
    position: absolute;
    top: 10px;
    right: 20px;
    font-size: 2em;
    color: #666;
    cursor: pointer;
}

#modalImage {
    width: 100%;
    border-radius: 15px;
}
```

---

### 5. 데이터 구조

#### 5.1 상품 데이터 (products.json)
```json
[
  {
    "id": "ENV000504",
    "name": "광동 비타500젤리 48g(48g*10개)",
    "spec": "48g(48g*10개)",
    "price": 8900,
    "brand": "광동",
    "category2": "젤리",
    "taste": "과일맛",
    "image": "https://example.com/image.jpg",
    "detailImage": "https://example.com/detail.jpg"
  }
]
```

**필드 설명:**
| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| id | string | ✅ | 고유 식별자 |
| name | string | ✅ | 상품명 |
| spec | string | ⬜ | 스펙/용량 |
| price | number | ✅ | 가격 (정수) |
| brand | string | ⬜ | 브랜드명 |
| category2 | string | ⬜ | 카테고리 |
| taste | string | ⬜ | 맛 분류 |
| image | string | ⬜ | 썸네일 이미지 URL |
| detailImage | string | ⬜ | 상세 이미지 URL |

---

#### 5.2 JavaScript 전역 변수 (v2.0)
```javascript
// 데이터
let productsData = [];           // 전체 상품 목록
let tastes = [];                 // 맛 카테고리 목록

// 필터
let excludedProducts = new Set(); // 제외된 상품 ID
let pinnedProducts = new Set();   // 고정된 상품 ID
let productQuantities = {};       // 상품별 수량 {productId: quantity}

// v2.0 추가
let currentBudget = 0;           // 현재 설정된 예산
let needsRegenerate = false;     // 재생성 필요 여부 플래그
```

---

#### 5.3 로컬스토리지 구조

**스낵박스 주문 정보 (snackboxOrder):**
```json
{
  "products": [
    {
      "name": "오레오 화이트크림",
      "price": 3500
    }
  ],
  "originalPrice": 50440,
  "discountAmount": 440,
  "finalPrice": 50000,
  "totalItems": 12
}
```

---

### 6. 사용 시나리오

#### 6.1 기본 시나리오
```
사용자: 홍길동

1. 페이지 접속
2. 예산 입력: 50,000원 (또는 "5만원" 버튼 클릭)
3. (선택) 맛 선택: 초콜릿, 딸기 선택
4. 🎁 스낵박스 만들기 버튼 클릭
   
   결과:
   - 12종 (총 12개) 상품 표시
   - 정가: 50,440원
   - 할인: -440원 (0.9% 할인)
   - 결제 금액: 50,000원

5. 상품 확인
6. 💳 결제하기 버튼 클릭
7. 결제 페이지로 이동 (다음 스토리보드에서 다룸)
```

---

#### 6.2 고급 시나리오 (v2.0 UX 개선)
```
사용자: 김철수

1. 예산 입력: 30,000원
2. 🎁 스낵박스 만들기
3. 특정 상품 제외:
   - "맛고을 종합캔디" ❌ 클릭
   - 페이드아웃 후 제거됨
4. 특정 상품 고정:
   - "새우깡 90g" 📌 클릭
   - 노란색 테두리 표시
   - 수량 조절 UI 나타남
5. 수량 변경 (v2.0 개선):
   - 새우깡 [ + ] 버튼 클릭
   - 1 → 2 → 3으로 변경
   - ✅ 소계만 업데이트: "3 × 2,000원 = 6,000원"
   - ✅ 다른 상품은 변경 없음
6. 🔄 다시 만들기 버튼 클릭
   - 새우깡 3개 + 나머지 상품으로 재구성
   - 제외된 "맛고을 종합캔디"는 나오지 않음
7. 결과 확인:
   - 10종 (총 15개) 상품
   - 새우깡 3개 포함
8. 💳 결제하기
   - ✅ 정상 진행 (needsRegenerate === false)
```

---

#### 6.3 경고 케이스 1: 수량 변경 후 재생성 없이 결제 (v2.0)
```
사용자: 이영희

1. 예산 입력: 40,000원
2. 🎁 스낵박스 만들기
3. 상품 고정: "오레오 화이트크림" 📌
4. 수량 변경: 1 → 5개
   - 소계: 5 × 3,500원 = 17,500원
   - ⚠️ needsRegenerate = true
5. 💳 결제하기 버튼 클릭 (다시 만들기 없이)
   
   시스템:
   ⚠️ 수량을 변경하셨습니다.
   "다시 만들기" 버튼을 눌러 스낵박스를 재구성한 후 결제해주세요!

6. 🔄 다시 만들기
   - 오레오 5개 + 나머지 상품으로 재구성
   - ✅ needsRegenerate = false
7. 💳 결제하기
   - ✅ 정상 진행
```

---

#### 6.4 경고 케이스 2: 고정 상품 예산 초과 (v2.0)
```
사용자: 박민수

1. 예산 입력: 20,000원
   - 허용 범위: 20,600원 (20,000 × 1.03)
2. 🎁 스낵박스 만들기
3. 여러 상품 고정:
   - 상품A (8,000원) 📌
   - 상품B (7,500원) 📌
   - 상품C (6,000원) 📌
4. 수량 증가:
   - 상품A: 1 → 2 (16,000원)
   - 상품B: 1 → 1 (7,500원)
   - 고정 총액: 23,500원 > 20,600원
5. 🔄 다시 만들기
   
   시스템:
   ⚠️ 예산 초과!
   
   고정된 상품의 총액이 예산을 초과했습니다.
   
   고정 상품 총액: 23,500원
   설정된 예산: 20,000원
   허용 범위: 20,600원
   
   수량을 조절하거나 일부 상품을 고정 해제한 후
   "다시 만들기"를 눌러주세요.

6. 수량 조정:
   - 상품A: 2 → 1 (8,000원)
   - 고정 총액: 15,500원 ✅
7. 🔄 다시 만들기
   - ✅ 정상 재생성
```

---

### 7. UI/UX 가이드라인

#### 7.1 컬러 팔레트 (v2.0 업데이트)
**Primary (보라색):**
- Base: #667eea
- Gradient End: #764ba2
- Hover: #5568d3 → #653a8b
- 사용: 스낵박스 만들기 버튼, 맛 필터 활성화

**Secondary (빨간색 - v2.0 추가):**
- Base: #ff6b6b
- Gradient End: #ee5a6f
- Hover: #ff5252 → #d84a5e
- 사용: 결제하기 버튼

**Accent:**
- Red: #ff6b6b (할인, 제거)
- Gold: #ffd700 (고정)
- Pink: #f093fb → #f5576c (다시 만들기)
- Blue: #4facfe → #00f2fe (처음으로)

**Success:**
- Green: #51cf66

**Background:**
- Light Gray: #f8f9fa
- White: #ffffff

**Text:**
- Dark: #333333
- Gray: #666666
- Light Gray: #999999

---

#### 7.2 타이포그래피
**Font Family:**
```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, 
             "Helvetica Neue", Arial, sans-serif;
```

**Font Sizes:**
| 용도 | 크기 | 예시 |
|------|------|------|
| H1 | 2.5em | 페이지 제목 |
| H2 | 1.8em | 섹션 제목 |
| H3 | 1.3em | 서브 제목 |
| Body | 1em | 본문 텍스트 |
| Button | 1.4em | 메인 버튼 |
| Small | 0.85em | 설명 텍스트 |

**Font Weights:**
- Regular: 400
- Semi-bold: 600
- Bold: 700

---

#### 7.3 간격 및 패딩
**기본 간격 시스템:**
```
5px, 8px, 10px, 12px, 15px, 20px, 25px, 30px, 45px
```

**적용 예:**
- 카드 패딩: 15px
- 섹션 여백: 30px
- 버튼 패딩: 18px 45px
- 그리드 간격: 10px ~ 20px

---

#### 7.4 애니메이션 & 트랜지션
**기본 트랜지션:**
```css
transition: all 0.3s ease;
```

**Hover 효과:**
```css
transform: translateY(-8px);
box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
```

**상품 제거 애니메이션:**
```css
transition: opacity 0.5s;
opacity: 0;
```

**모달 페이드인:**
```css
display: none → block
opacity: 0 → 1 (CSS transition)
```

**버튼 클릭 효과:**
```css
.generate-btn:active {
    transform: translateY(0);
}
```

---

#### 7.5 반응형 디자인

**PC/태블릿 (768px 이상):**
- 상품 그리드: 3-4열 (auto-fill, minmax(280px, 1fr))
- 맛 필터: 5-6열
- 컨테이너 최대 너비: 1200px

**모바일 (768px 미만):**
```css
@media (max-width: 768px) {
    .products-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
    }
    
    .quick-buttons {
        grid-template-columns: repeat(3, 1fr);
    }
    
    #tasteFilters {
        grid-template-columns: repeat(2, 1fr);
    }
    
    .results-header {
        grid-template-columns: 1fr;
    }
}
```

---

### 8. 테스트 시나리오

#### 8.1 기능 테스트
**예산 입력:**
- [ ] 1,000원 미만 입력 시 에러
- [ ] 빠른 선택 버튼 동작
- [ ] 숫자 외 입력 불가

**맛 선택:**
- [ ] 접힘/펼침 동작
- [ ] 다중 선택 가능
- [ ] "전체" 선택 시 다른 것 해제
- [ ] 개별 선택 시 "전체" 해제

**스낵박스 생성:**
- [ ] 정상 생성 (535개 상품 로드)
- [ ] 맛 필터 적용
- [ ] 예산 범위 내 선택 (+3%)
- [ ] 결과 표시 (정가, 할인, 결제 금액)

**상품 제외:**
- [ ] 클릭 시 페이드아웃
- [ ] 재생성 시 나오지 않음
- [ ] 필터 초기화 시 복구

**상품 고정:**
- [ ] 클릭 시 노란색 테두리
- [ ] 재생성 시 항상 포함
- [ ] 고정 해제 가능

**수량 조절 (v2.0):**
- [ ] 고정 상품만 수량 조절 UI 표시
- [ ] [ - ] 버튼: 최소 1개
- [ ] [ + ] 버튼: 무제한 (예산 범위 내)
- [ ] 수량 변경 시 소계만 업데이트
- [ ] 다른 상품은 변경 없음
- [ ] 재생성 전까지 needsRegenerate = true

**다시 만들기:**
- [ ] 고정 상품 유지
- [ ] 제외 상품 제외
- [ ] 변경된 수량 반영 (v2.0)
- [ ] needsRegenerate 초기화 (v2.0)

**필터 초기화:**
- [ ] 모든 고정 해제
- [ ] 모든 제외 해제
- [ ] 모든 수량 1로 리셋 (v2.0)
- [ ] 즉시 재생성

**결제하기 (v2.0):**
- [ ] 수량 변경 후 재생성 없이 클릭 시 경고
- [ ] 고정 상품 예산 초과 시 경고
- [ ] 정상 케이스: localStorage 저장 및 리다이렉트

---

#### 8.2 UX 테스트 (v2.0)
**시나리오 1: 수량 변경 UX**
```
1. 상품 고정
2. 수량 1 → 5로 변경
3. 확인: 소계만 업데이트, 다른 상품 변경 없음
4. "결제하기" 클릭
5. 확인: 경고 알림 표시
6. "다시 만들기" 클릭
7. 확인: 5개로 재구성됨
8. "결제하기" 클릭
9. 확인: 정상 진행
```

**시나리오 2: 예산 초과 경고**
```
1. 20,000원 예산 설정
2. 고가 상품 3개 고정
3. 각 수량 증가
4. "다시 만들기" 클릭
5. 확인: 예산 초과 경고 표시
6. 수량 또는 고정 해제
7. "다시 만들기" 클릭
8. 확인: 정상 재생성
```

---

#### 8.3 엣지 케이스
- [ ] productsData 로드 실패
- [ ] 이미지 로드 실패 (플레이스홀더 표시)
- [ ] 맛 선택 후 상품 없음
- [ ] 고정 상품만으로 예산 초과
- [ ] 최소 예산 (1,000원)으로 스낵박스 생성
- [ ] 최대 예산 (200,000원)으로 스낵박스 생성

---

### 9. 성능 최적화

#### 9.1 이미지 최적화
- Lazy loading 적용
- WebP 포맷 권장
- 적절한 크기로 리사이즈
- 플레이스홀더 사용 (로드 실패 시)

#### 9.2 JavaScript 최적화
- 이벤트 위임 (Event Delegation)
- 디바운싱/쓰로틀링 (필요 시)
- 불필요한 재렌더링 방지
- v2.0: 수량 변경 시 전체 재생성 방지

#### 9.3 CSS 최적화
- CSS Grid / Flexbox 활용
- 하드웨어 가속 (transform, opacity)
- 최소한의 리플로우/리페인트
- 트랜지션 최적화

---

### 10. 브라우저 지원

**데스크톱:**
- Chrome: 최신 2개 버전
- Safari: 최신 2개 버전
- Firefox: 최신 2개 버전
- Edge: 최신 2개 버전

**모바일:**
- Mobile Safari (iOS 12+)
- Chrome Mobile (Android 8+)
- Samsung Internet

---

### 11. 개발 우선순위

#### Phase 1 (MVP - 완료 ✅)
- ✅ 예산 입력
- ✅ 스낵박스 자동 생성
- ✅ 상품 표시
- ✅ 기본 반응형 디자인

#### Phase 2 (고급 기능 - 완료 ✅)
- ✅ 맛 선택 필터 (기본 접힘)
- ✅ 상품 제외/고정
- ✅ 수량 조절
- ✅ 상세 이미지 모달
- ✅ v2.0: 버튼 색상 변경
- ✅ v2.0: 수량 변경 UX 개선
- ✅ v2.0: 결제 전 검증

#### Phase 3 (향후 계획)
- ⬜ 실제 PG 연동
- ⬜ 회원가입/로그인
- ⬜ 주문 내역 조회
- ⬜ 찜하기/위시리스트

---

### 12. 변경 이력

**v2.0 (2024-02-12)**
- 🎨 버튼 색상 변경:
  - 스낵박스 만들기: 골드 → 보라색 그라데이션
  - 결제하기: 골드 → 빨간색 그라데이션
- 🔧 수량 변경 UX 개선:
  - 즉시 재생성 제거
  - 소계만 업데이트
  - "다시 만들기"로 재구성
- 🚨 결제 전 검증 추가:
  - 수량 변경 후 재생성 확인
  - 고정 상품 예산 초과 검증

**v1.0 (2024-02-11)**
- 초기 버전 작성
- 모든 핵심 기능 정의

---

## 📞 참고 사항

**GitHub 저장소:**
```
https://github.com/mkrr87-cmd/snackbox-shop
```

**데모 URL:**
- PC: https://8000-il0bl09k17u2y39u0238q-c81df28e.sandbox.novita.ai/index.html
- Mobile: https://8000-il0bl09k17u2y39u0238q-c81df28e.sandbox.novita.ai/mobile.html

**문서:**
- 스토리보드 v1: STORYBOARD.md
- 스토리보드 v2: STORYBOARD_v2.md (본 문서)

---

**작성자:** AI Assistant  
**최종 업데이트:** 2024년 2월 12일  
**버전:** 2.0
