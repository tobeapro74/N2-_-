# 트러블슈팅 가이드

이 문서는 N2골프 자금관리 시스템 개발 중 발생한 문제와 해결 방법을 정리합니다.

## 목차
1. [이미지 로드 실패 (CSP 정책)](#1-이미지-로드-실패-csp-정책)
2. [Service Worker 외부 리소스 차단](#2-service-worker-외부-리소스-차단)
3. [Vercel 서버리스 캐시 불일치](#3-vercel-서버리스-캐시-불일치)
4. [Vercel 배포 에러 (functions/builds 충돌)](#4-vercel-배포-에러-functionsbuilds-충돌)
5. [URL 미리보기 이미지 안 보임](#5-url-미리보기-이미지-안-보임)
6. [웹사이트 속도 느림](#6-웹사이트-속도-느림)
7. [모바일 터치 이벤트 문제](#7-모바일-터치-이벤트-문제)
8. [로딩 인디케이터 문제](#8-로딩-인디케이터-문제)
9. [이미지 업로드 실패 (Service Worker POST 캐싱)](#9-이미지-업로드-실패-service-worker-post-캐싱)
10. [커뮤니티 이미지 표시 안됨 (Template onload 이벤트)](#10-커뮤니티-이미지-표시-안됨-template-onload-이벤트)
11. [커뮤니티 입력창(Textarea) 크기 문제](#11-커뮤니티-입력창textarea-크기-문제)
12. [성능 최적화 마이그레이션 (캐싱 레이어)](#12-성능-최적화-마이그레이션-캐싱-레이어)
13. [CDN 캐시로 인한 다른 사용자 정보 노출 (보안)](#13-cdn-캐시로-인한-다른-사용자-정보-노출-보안)
14. [회원 상태 수정 후 화면 미반영](#14-회원-상태-수정-후-화면-미반영)
15. [일정 상태가 "오픈전"으로 표시 (Cron 실행 후에도)](#15-일정-상태가-오픈전으로-표시-cron-실행-후에도)
16. [예약 신청시간이 UTC로 표시](#16-예약-신청시간이-utc로-표시)
17. [회원 비밀번호 미설정 (로그인 불가)](#17-회원-비밀번호-미설정-로그인-불가)
18. [일상톡톡 동영상 업로드 오류 (Safari / Vercel 본문 한도)](#18-일상톡톡-동영상-업로드-오류-safari--vercel-본문-한도)
19. [홈 총잔액·이번 달 지출이 JSON과 다름 / 이번 달 지출 0원](#19-홈-총잔액이번-달-지출이-datajson과-다름--이번-달-지출-0원)
20. [일정 상태 confirmed가 목록에서 '취소'로 표시](#20-일정-상태-confirmed가-목록에서-취소로-표시)
21. [MongoDB 직접 수정 후 Vercel 캐시 불일치](#21-mongodb-직접-수정-후-vercel-캐시-불일치)

---

## 1. 이미지 로드 실패 (CSP 정책)

### 증상
```
Refused to load the image 'https://res.cloudinary.com/...' because it violates
the following Content Security Policy directive: "img-src 'self' data:"
```

브라우저 콘솔에서 위 에러가 발생하고, Cloudinary 이미지가 표시되지 않음.

### 원인
`app.js`의 Helmet CSP 설정에서 `img-src`에 Cloudinary 도메인이 허용되지 않음.

### 해결 방법

**app.js** 수정:
```javascript
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      // ... 기타 설정
      imgSrc: ["'self'", "data:", "https://res.cloudinary.com", "https://*.cloudinary.com"],
    },
  },
}));
```

### 확인 방법
1. 브라우저 개발자 도구(F12) → Console 탭
2. CSP 관련 에러 메시지 확인
3. Network 탭에서 이미지 요청 상태 확인

---

## 2. Service Worker 외부 리소스 차단

### 증상
```
sw.js:46 Connecting to 'https://res.cloudinary.com/...' violates the following
Content Security Policy directive: "connect-src 'self' cdn.jsdelivr.net"
```

CSP `img-src`를 수정했는데도 이미지가 로드되지 않음.

### 원인
1. Service Worker가 모든 fetch 요청을 가로채서 처리
2. Service Worker의 `fetch()` 호출은 `connect-src` CSP 정책을 따름
3. 외부 도메인이 `connect-src`에 없으면 차단됨

### 해결 방법

**1단계: CSP connect-src 수정 (app.js)**
```javascript
connectSrc: ["'self'", "cdn.jsdelivr.net", "https://res.cloudinary.com", "https://*.cloudinary.com"],
```

**2단계: Service Worker에서 외부 요청 제외 (public/sw.js)**
```javascript
self.addEventListener('fetch', event => {
  const url = new URL(event.request.url);

  // 외부 도메인 요청은 Service Worker가 처리하지 않음
  if (url.origin !== self.location.origin) {
    return;  // 브라우저가 직접 처리하도록 함
  }

  event.respondWith(
    // ... 기존 로직
  );
});
```

**3단계: 캐시 버전 업데이트**
```javascript
const CACHE_NAME = 'n2golf-v2';  // v1 → v2
```

### 테스트 방법
1. 개발자 도구 → Application → Service Workers → Unregister
2. Application → Storage → Clear site data
3. 페이지 새로고침 (Ctrl+Shift+R)

---

## 3. Vercel 서버리스 캐시 불일치

### 증상
- 댓글 삭제 후 "댓글을 찾을 수 없습니다" 에러
- 새로 추가한 이미지가 보이지 않음
- 데이터 변경이 즉시 반영되지 않음

### 원인
Vercel 서버리스 환경에서 각 요청이 다른 인스턴스에서 처리됨.
- 인스턴스 A: 데이터 삭제 → 자체 캐시 업데이트
- 인스턴스 B: 삭제된 데이터 조회 → 오래된 캐시 반환

```
[인스턴스 A] ──삭제──> MongoDB (성공)
                         ↑
[인스턴스 B] ──조회──> 자체 캐시 (오래된 데이터)
```

### 해결 방법

**1. 비동기 직접 조회 메서드 추가 (models/database.js)**
```javascript
async getTableAsync(name) {
  if (useMongoDb) {
    try {
      const collection = await this.getCollection(name);
      const data = await collection.find({}).toArray();
      this.mongoCache[name] = data;  // 캐시도 업데이트
      return data;
    } catch (error) {
      return this.mongoCache[name] || [];
    }
  }
  return this.data[name] || [];
}
```

**2. 중요한 API에서 getTableAsync() 사용**
```javascript
// 변경 전 (캐시 사용 - 문제 발생)
const comments = db.getTable('schedule_comments');
const comment = db.findById('schedule_comments', commentId);

// 변경 후 (MongoDB 직접 조회)
const comments = await db.getTableAsync('schedule_comments');
const comment = comments.find(c => c.id === commentId);
```

### 적용 대상 API
- 댓글 목록 조회: `GET /:id/comments`
- 댓글 수정: `PUT /comments/:commentId`
- 댓글 삭제: `DELETE /comments/:commentId`
- 리액션 처리: `POST /comments/:commentId/reaction`

### 주의사항
- 읽기 전용 페이지는 `getTable()` 사용 가능 (성능상 이점)
- 데이터 변경이 중요한 API만 `getTableAsync()` 사용
- 너무 많이 사용하면 MongoDB 요청 증가로 비용 발생

---

## 4. Vercel 배포 에러 (functions/builds 충돌)

### 증상
```
Error: The `functions` property cannot be used in conjunction with the `builds` property.
```

### 원인
`vercel.json`에서 `functions`와 `builds` 속성을 동시에 사용할 수 없음.

### 해결 방법

**vercel.json 수정:**
```json
{
  "version": 2,
  "functions": {
    "api/index.js": {
      "maxDuration": 30
    }
  },
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/api/index.js"
    }
  ]
}
```

`builds` 대신 `functions`와 `rewrites` 조합 사용.

---

## 5. URL 미리보기 이미지 안 보임

### 증상
- 댓글에 링크를 붙여넣었는데 썸네일 이미지가 안 보임
- 일부 사이트만 이미지가 안 보임 (예: 유튜브)

### 원인별 해결

#### 5.1 User-Agent 차단

일부 사이트(다음, 네이버 등)는 봇 User-Agent를 차단합니다.

**해결: 브라우저 User-Agent 사용**
```javascript
const response = await fetch(targetUrl, {
  headers: {
    'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36...',
    'Accept': 'text/html,application/xhtml+xml...',
    'Accept-Language': 'ko-KR,ko;q=0.9'
  }
});
```

#### 5.2 유튜브/쇼츠 특별 처리

유튜브는 서버 IP를 차단하므로 썸네일 URL을 직접 생성합니다.

```javascript
// 유튜브 URL 감지 (일반 영상, 쇼츠, 공유링크, 임베드)
const youtubeMatch = targetUrl.match(
  /(?:youtube\.com\/watch\?v=|youtu\.be\/|youtube\.com\/embed\/|youtube\.com\/shorts\/)([a-zA-Z0-9_-]{11})/
);
if (youtubeMatch) {
  const videoId = youtubeMatch[1];
  return { image: `https://img.youtube.com/vi/${videoId}/hqdefault.jpg` };
}
```

#### 5.3 틱톡 oEmbed API

틱톡은 oEmbed API로 실제 썸네일을 가져옵니다.

```javascript
const oembedUrl = `https://www.tiktok.com/oembed?url=${encodeURIComponent(targetUrl)}`;
const data = await fetch(oembedUrl).then(r => r.json());
// data.thumbnail_url 사용
```

#### 5.4 기타 SNS (Instagram, Facebook, Threads, X)

서버에서 봇 차단하는 플랫폼은 각 플랫폼 로고를 표시합니다.
실제 썸네일은 가져올 수 없으므로 로고로 대체합니다.

#### 5.5 CSP에서 외부 이미지 차단

모든 외부 이미지를 허용하려면:
```javascript
imgSrc: ["'self'", "data:", "https:", "http:"],
```

### 진단 방법
1. Network 탭에서 `url-preview` 요청 확인
2. Response의 `image` 필드 값 확인
3. 비어있으면 파싱 문제, 있으면 CSP 문제

---

## 빠른 진단 체크리스트

### 이미지가 안 보일 때
1. [ ] 브라우저 콘솔에서 CSP 에러 확인
2. [ ] `img-src`에 이미지 도메인 추가
3. [ ] `connect-src`에도 추가 (Service Worker 사용 시)
4. [ ] Service Worker 캐시 삭제 후 재시작

### 데이터 동기화 문제
1. [ ] Vercel 서버리스 환경인지 확인
2. [ ] 해당 API가 `getTable()` 사용하는지 확인
3. [ ] `getTableAsync()`로 변경
4. [ ] 배포 후 테스트

### 배포 실패 시
1. [ ] `vercel.json` 문법 오류 확인
2. [ ] `functions`와 `builds` 동시 사용 여부 확인
3. [ ] 로컬에서 `npx vercel --prod` 실행하여 상세 에러 확인

---

## 6. 웹사이트 속도 느림

### 증상
- 페이지 로딩이 2초 이상 걸림
- MongoDB 업그레이드(M0 → M10)에도 속도 개선 없음
- 첫 방문 시 특히 느림

### 원인별 해결

#### 6.1 gzip 압축 미적용

**확인 방법:**
```bash
curl -H "Accept-Encoding: gzip" -I https://your-site.vercel.app
```
응답 헤더에 `Content-Encoding: gzip`이 없으면 압축 미적용.

**해결:**
```javascript
// app.js
const compression = require('compression');
app.use(compression({
  level: 6,
  threshold: 1024
}));
```

#### 6.2 정적 파일 캐싱 없음

**확인 방법:**
Network 탭에서 CSS/JS 요청이 매번 200 OK인지 확인.
304 Not Modified가 나와야 캐싱 동작 중.

**해결:**
```javascript
// app.js
app.use(express.static(path.join(__dirname, 'public'), {
  maxAge: '1d',
  etag: true,
  lastModified: true
}));
```

#### 6.3 MongoDB 연결 풀 부족

**증상:**
- 동시 요청 시 응답 지연
- 간헐적인 타임아웃

**해결:**
```javascript
// models/database.js
mongoClient = new MongoClient(MONGODB_URI, {
  maxPoolSize: 50,   // 기존 10 → 50
  minPoolSize: 5,
  maxIdleTimeMS: 30000
});
```

#### 6.4 MongoDB 인덱스 없음

**확인 방법:**
MongoDB Atlas → 컬렉션 → Indexes 탭에서 인덱스 확인.
`_id` 외에 인덱스가 없으면 문제.

**해결:**
```bash
node scripts/create-indexes.js
```

**주요 인덱스:**
- `reservations.schedule_id`
- `schedule_comments.schedule_id`
- `schedules.play_date`
- `finances.transaction_date`

#### 6.5 Vercel Cold Start

**증상:**
- 한동안 접속 없다가 첫 요청 시 3-5초 소요
- 이후 요청은 빠름

**원인:**
서버리스 함수가 유휴 상태에서 깨어나는 시간.

**완화 방법:**
1. 정적 자산은 캐싱으로 빠르게 로드
2. 중요 API는 최소한의 연결로 응답
3. (유료) Vercel Pro의 Always On 기능 사용

#### 6.6 쿼리 최적화 미적용

**증상:**
- API 응답이 느림
- 여러 데이터를 조회하는 페이지가 특히 느림

**해결 1: Promise.all로 병렬 처리**
```javascript
// 순차 실행 (느림)
const comments = await db.getTableAsync('schedule_comments');
const reactions = await db.getTableAsync('comment_reactions');

// 병렬 실행 (빠름)
const [comments, reactions] = await Promise.all([
  db.getTableAsync('schedule_comments'),
  db.getTableAsync('comment_reactions')
]);
```

**해결 2: Projection으로 필요한 필드만 조회**
```javascript
// 모든 필드 조회 (비효율)
const members = await db.getTableAsync('members');

// 필요한 필드만 조회 (최적화)
const members = await db.getTableAsync('members', {
  projection: { id: 1, name: 1 }
});
```

#### 6.7 이미지 최적화 미적용

**증상:**
- 이미지가 많은 페이지 로딩 느림
- Cloudinary 이미지 용량이 큼

**해결 1: Cloudinary URL 최적화**
```javascript
// utils/validator.js의 optimizeCloudinaryUrl() 사용
// /upload/ → /upload/f_auto,q_auto/ 변환
```

**해결 2: Lazy Loading 적용**
```html
<img src="..." loading="lazy" alt="...">
```

### 성능 진단 체크리스트

1. [ ] Network 탭에서 가장 느린 요청 확인
2. [ ] gzip 압축 적용 여부 확인
3. [ ] 정적 파일 304 응답 확인
4. [ ] MongoDB Atlas Performance Advisor 확인
5. [ ] 인덱스 생성 여부 확인
6. [ ] Promise.all 병렬 처리 적용 여부 확인
7. [ ] 이미지 lazy loading 적용 여부 확인

### 성능 측정 도구

- **Lighthouse**: Chrome DevTools → Lighthouse 탭
- **WebPageTest**: https://www.webpagetest.org/
- **MongoDB Atlas**: Performance Advisor, Real-Time Performance Panel

---

## 7. 모바일 터치 이벤트 문제

### 7.1 스크롤 시 실수로 클릭됨

#### 증상
- 화면을 위아래로 스크롤하려고 터치했는데 버튼/카드가 클릭됨
- 골프장 카드를 터치해서 스크롤하면 가이드 페이지가 열림

#### 원인
`touchend` 이벤트에서 스크롤과 탭을 구분하지 않고 무조건 클릭 실행.

#### 해결 방법

**터치 시작/끝 위치 비교:**
```javascript
let touchStartY = 0;
let touchStartX = 0;
const SCROLL_THRESHOLD = 10; // 10px 이상 움직이면 스크롤로 판단

el.addEventListener('touchstart', function(e) {
  if (e.touches.length > 0) {
    touchStartY = e.touches[0].clientY;
    touchStartX = e.touches[0].clientX;
  }
  el.classList.add('pressed');
}, { passive: true });

el.addEventListener('touchend', function(e) {
  el.classList.remove('pressed');

  if (e.changedTouches.length > 0) {
    const touchEndY = e.changedTouches[0].clientY;
    const touchEndX = e.changedTouches[0].clientX;
    const deltaY = Math.abs(touchEndY - touchStartY);
    const deltaX = Math.abs(touchEndX - touchStartX);

    // 스크롤로 판단되면 클릭 실행 안 함
    if (deltaY > SCROLL_THRESHOLD || deltaX > SCROLL_THRESHOLD) {
      return;
    }
  }

  if (e.cancelable) e.preventDefault();
  handleClick(e);
}, { passive: false });
```

### 7.2 모바일에서 클릭이 안 됨

#### 증상
- PC에서는 클릭이 되는데 모바일에서 터치해도 반응 없음
- div 요소에 onclick 속성을 사용한 경우 발생

#### 원인
- 인라인 `onclick`은 모바일에서 신뢰성이 낮음
- 터치 이벤트와 클릭 이벤트의 처리 방식 차이

#### 해결 방법

**인라인 onclick 대신 이벤트 리스너 사용:**
```javascript
// 변경 전 (문제 발생)
<div onclick="handleClick()">...</div>

// 변경 후
<div class="clickable" data-id="123">...</div>

<script>
document.querySelectorAll('.clickable').forEach(function(el) {
  el.addEventListener('touchend', function(e) {
    if (e.cancelable) e.preventDefault();
    handleClick(el.dataset.id);
  }, { passive: false });

  el.addEventListener('click', function() {
    handleClick(el.dataset.id);
  });
});
</script>
```

### 7.3 터치 피드백 없음

#### 증상
- 버튼/카드를 터치해도 눌린 느낌이 없음
- 터치했는지 시각적으로 확인이 안 됨

#### 해결 방법

**CSS 터치 피드백:**
```css
.btn {
  -webkit-tap-highlight-color: transparent;
  transition: all 0.15s ease;
}

.btn:not(:disabled):active,
.btn:not(:disabled).pressed {
  transform: scale(0.95);
  opacity: 0.9;
}
```

**JavaScript pressed 클래스:**
```javascript
el.addEventListener('touchstart', function() {
  el.classList.add('pressed');
}, { passive: true });

el.addEventListener('touchend', function() {
  el.classList.remove('pressed');
}, { passive: true });

el.addEventListener('touchcancel', function() {
  el.classList.remove('pressed');
}, { passive: true });
```

### 7.4 동적으로 생성된 요소의 터치 피드백

#### 증상
- 페이지 로드 후 동적으로 생성된 카드(날씨, 교통 등)에 터치 피드백이 안 됨

#### 원인
- DOM 로드 시점에 요소가 없어서 이벤트 바인딩이 안 됨

#### 해결 방법

**동적 요소 생성 후 이벤트 바인딩:**
```javascript
// 동적 콘텐츠 생성 후 호출
function bindDynamicTouchEvents() {
  const SCROLL_THRESHOLD = 10;

  document.querySelectorAll('.dynamic-card-link').forEach(function(el) {
    let touchStartY = 0;
    let touchStartX = 0;

    el.addEventListener('touchstart', function(e) {
      if (e.touches.length > 0) {
        touchStartY = e.touches[0].clientY;
        touchStartX = e.touches[0].clientX;
      }
      el.classList.add('pressed');
    }, { passive: true });

    el.addEventListener('touchend', function(e) {
      el.classList.remove('pressed');
      if (e.changedTouches.length > 0) {
        const deltaY = Math.abs(e.changedTouches[0].clientY - touchStartY);
        const deltaX = Math.abs(e.changedTouches[0].clientX - touchStartX);
        if (deltaY > SCROLL_THRESHOLD || deltaX > SCROLL_THRESHOLD) {
          e.preventDefault();
          return;
        }
      }
    }, { passive: false });

    el.addEventListener('touchcancel', function() {
      el.classList.remove('pressed');
    }, { passive: true });
  });
}

// 동적 콘텐츠 로드 후 호출
async function loadDynamicContent() {
  container.innerHTML = dynamicHtml;
  bindDynamicTouchEvents();  // 생성 후 바인딩
}
```

### 모바일 터치 체크리스트

1. [ ] 인라인 onclick 대신 이벤트 리스너 사용
2. [ ] touchstart/touchend/touchcancel 모두 처리
3. [ ] 스크롤 vs 탭 구분 (터치 이동 거리 체크)
4. [ ] 시각적 터치 피드백 (pressed 클래스)
5. [ ] `-webkit-tap-highlight-color: transparent` 설정
6. [ ] 동적 요소는 생성 후 이벤트 바인딩

---

## 8. 로딩 인디케이터 문제

### 8.1 로딩 표시 후 페이지 이동 안 됨

#### 증상
- "조회중..." 로딩 오버레이가 표시되고 5초 후 사라짐
- 페이지가 이동하지 않고 현재 페이지에 머무름
- 모바일에서 주로 발생

#### 원인
`showGlobalLoading()` 호출 후 기본 링크 동작(`<a href>`)에 의존했으나,
로딩 오버레이가 화면을 덮어 클릭 이벤트가 차단됨.

#### 해결 방법

**기본 동작 대신 직접 이동:**
```javascript
// 변경 전 (문제)
el.addEventListener('touchend', function(e) {
  if (window.showGlobalLoading) window.showGlobalLoading();
  // 기본 링크 동작에 의존 → 로딩 오버레이가 클릭을 차단
}, { passive: true });

// 변경 후 (해결)
el.addEventListener('touchend', function(e) {
  e.preventDefault();  // 기본 동작 방지
  if (window.showGlobalLoading) window.showGlobalLoading();
  window.location.href = el.getAttribute('href');  // 직접 이동
}, { passive: false });  // preventDefault 사용하려면 passive: false
```

### 8.2 로딩 인디케이터가 안 나옴

#### 증상
- 카드/버튼 터치 시 로딩 없이 바로 페이지 이동
- 데스크톱에서는 로딩이 나오는데 모바일에서만 안 나옴

#### 원인
1. 터치 이벤트 핸들러에서 `showGlobalLoading()` 호출 누락
2. `isTap` 플래그가 false로 설정되어 조건문 통과 못함

#### 해결 방법

**터치 이벤트에서 명시적 호출:**
```javascript
el.addEventListener('touchend', function(e) {
  el.classList.remove('pressed');
  if (isTap) {
    e.preventDefault();
    var href = el.getAttribute('href');
    if (href && href.startsWith('/')) {
      if (window.showGlobalLoading) window.showGlobalLoading();  // 명시적 호출
      window.location.href = href;
    }
  }
}, { passive: false });
```

### 8.3 스크롤할 때 로딩이 뜸

#### 증상
- 화면을 스크롤하려고 터치했는데 로딩 인디케이터가 나타남
- 카드/버튼 위에서 스크롤 시 원하지 않는 페이지 이동

#### 원인
`touchend`에서 스크롤과 탭을 구분하지 않음

#### 해결 방법

**touchmove에서 isTap 플래그 업데이트:**
```javascript
var isTap = false;
var touchStartX = 0;
var touchStartY = 0;
var SCROLL_THRESHOLD = 10;  // 10px 이상 움직이면 스크롤

el.addEventListener('touchstart', function(e) {
  if (e.touches.length > 0) {
    touchStartX = e.touches[0].clientX;
    touchStartY = e.touches[0].clientY;
    isTap = true;  // 터치 시작 시 true
  }
}, { passive: true });

el.addEventListener('touchmove', function(e) {
  if (e.touches.length > 0) {
    var deltaX = Math.abs(e.touches[0].clientX - touchStartX);
    var deltaY = Math.abs(e.touches[0].clientY - touchStartY);
    if (deltaX > SCROLL_THRESHOLD || deltaY > SCROLL_THRESHOLD) {
      isTap = false;  // 스크롤로 판단되면 false
    }
  }
}, { passive: true });

el.addEventListener('touchend', function(e) {
  if (isTap) {  // 탭일 때만 페이지 이동
    e.preventDefault();
    if (window.showGlobalLoading) window.showGlobalLoading();
    window.location.href = el.getAttribute('href');
  }
}, { passive: false });
```

### 8.4 로딩 인디케이터가 계속 남아있음

#### 증상
- 페이지 이동 후에도 로딩 오버레이가 안 사라짐
- 뒤로가기 시 로딩 오버레이가 남아있음

#### 원인
`pageshow` 이벤트 핸들러 미등록 또는 bfcache(뒤로-앞으로 캐시) 문제

#### 해결 방법

**pageshow 이벤트에서 숨김 처리:**
```javascript
// 뒤로가기/앞으로가기 시에도 동작
window.addEventListener('pageshow', function(e) {
  hideLoading();
});

// 페이지 로드 완료 시
window.addEventListener('load', function() {
  hideLoading();
});

// 탭 전환 시
document.addEventListener('visibilitychange', function() {
  if (document.visibilityState === 'visible') {
    hideLoading();
  }
});
```

### 8.5 Service Worker 캐시 때문에 변경사항 반영 안 됨

#### 증상
- 코드를 수정했는데 모바일에서 이전 동작 유지
- 브라우저 캐시 삭제해도 안 됨
- "새 버전이 있습니다" 알림이 안 뜸

#### 원인
Service Worker가 이전 버전의 JavaScript를 캐시에서 제공

#### 해결 방법

**1단계: 캐시 버전 업데이트 (public/sw.js)**
```javascript
// 버전 번호 증가
const CACHE_NAME = 'n2golf-v10';  // v9 → v10
```

**2단계: 배포**
```bash
git add .
git commit -m "[수정] 로딩 인디케이터 수정 및 캐시 갱신"
git push
```

**3단계: 사용자 측 캐시 정리 (필요시)**
```
브라우저 설정 → 사이트 데이터 삭제 → 해당 사이트 선택 → 삭제
또는
개발자 도구 → Application → Storage → Clear site data
```

### 로딩 인디케이터 체크리스트

1. [ ] `showGlobalLoading()` 호출 직후 `window.location.href`로 이동
2. [ ] `e.preventDefault()` 사용하여 기본 링크 동작 방지
3. [ ] `passive: false` 설정 (preventDefault 사용 시 필수)
4. [ ] 스크롤/탭 구분을 위한 isTap 플래그 사용
5. [ ] SCROLL_THRESHOLD (10px) 이상 이동 시 스크롤로 판단
6. [ ] touchcancel 이벤트에서 pressed 클래스 제거
7. [ ] pageshow, load, visibilitychange에서 hideLoading 호출
8. [ ] Service Worker 캐시 버전 업데이트

---

## 9. 이미지 업로드 실패 (Service Worker POST 캐싱)

### 증상
```
sw.js:60 Uncaught (in promise) TypeError: Failed to execute 'put' on 'Cache':
Request method 'POST' is unsupported
```

이미지 업로드 시 스피너가 돌다가 멈추거나, 업로드가 실패하는 것처럼 보임.

### 원인
Service Worker의 fetch 이벤트 핸들러에서 **모든 요청**을 캐시하려고 시도.
HTTP Cache API는 GET 요청만 캐싱 가능하며, POST 요청을 캐싱하려고 하면 에러 발생.

```javascript
// 문제의 코드
event.respondWith(
  fetch(event.request)
    .then(response => {
      // POST 요청도 캐싱 시도 → 에러!
      cache.put(event.request, responseClone);
      return response;
    })
);
```

### 해결 방법

**public/sw.js 수정:**
```javascript
self.addEventListener('fetch', event => {
  const url = new URL(event.request.url);

  // 외부 도메인 요청은 Service Worker가 처리하지 않음
  if (url.origin !== self.location.origin) {
    return;
  }

  // POST 요청은 캐시할 수 없으므로 그대로 네트워크로 전달
  if (event.request.method !== 'GET') {
    return;  // 핵심: POST, PUT, DELETE 등은 처리하지 않음
  }

  event.respondWith(
    fetch(event.request)
      .then(response => {
        if (response.status === 200) {
          const responseClone = response.clone();
          caches.open(CACHE_NAME)
            .then(cache => {
              cache.put(event.request, responseClone);
            });
        }
        return response;
      })
      .catch(() => {
        return caches.match(event.request);
      })
  );
});
```

**캐시 버전 업데이트:**
```javascript
const CACHE_NAME = 'n2golf-v13';  // 버전 증가
```

### 브라우저 캐시 정리 (사용자)

수정 후에도 문제가 지속되면 이전 Service Worker가 캐시되어 있음.

**방법 1: 개발자 도구**
1. F12 → Application 탭
2. Service Workers → Update on reload 체크
3. Storage → Clear site data

**방법 2: 콘솔에서 직접 해제**
```javascript
navigator.serviceWorker.getRegistrations().then(regs => regs.forEach(r => r.unregister())).then(() => location.reload())
```

**방법 3: 브라우저 설정**
설정 → 개인정보 → 사이트 데이터 → 해당 사이트 삭제

### 확인 방법
1. 개발자 도구 Console 탭에서 에러 확인
2. `Request method 'POST' is unsupported` 메시지가 없어야 함
3. 이미지 업로드 후 체크 아이콘(✓) 표시 확인

### 연관 이슈
- POST 외에도 PUT, DELETE 요청에서 동일한 문제 발생 가능
- 댓글 작성, 수정, 삭제 API 모두 영향받음

---

## 10. 커뮤니티 이미지 표시 안됨 (Template onload 이벤트)

### 증상
- 커뮤니티 댓글/게시글에 이미지 업로드는 성공 (Cloudinary URL 반환)
- 서버에 image_url이 정상 저장됨
- 하지만 화면에 이미지가 표시되지 않음
- 개발자 도구에서 확인하면 `d-none` 클래스가 그대로 남아있음

```html
<!-- 문제 상황: src는 설정되었지만 d-none이 제거되지 않음 -->
<div class="comment-image-container d-none mb-2">
  <img class="comment-image" src="https://res.cloudinary.com/...">
</div>
```

### 원인
HTML `<template>` 요소에서 `cloneNode()`로 복사한 요소는 **DocumentFragment** 상태입니다.
DocumentFragment는 실제 DOM에 추가되기 전까지 이미지의 `onload` 이벤트가 발생하지 않습니다.

```javascript
// 문제의 코드
function createCommentElement(comment) {
  const clone = commentTemplate.content.cloneNode(true);
  const card = clone.querySelector('.comment-card');

  // 이미지 표시
  if (comment.image_url) {
    const imageContainer = card.querySelector('.comment-image-container');
    const imageEl = card.querySelector('.comment-image');

    // onload 이벤트에 의존 → DocumentFragment에서는 발생 안 함!
    imageEl.onload = () => {
      imageContainer.classList.remove('d-none');
    };
    imageEl.src = comment.image_url;
  }

  return clone; // DOM에 추가되기 전이므로 onload 미발생
}
```

### 해결 방법
`onload` 이벤트에 의존하지 않고, `image_url`이 있으면 **즉시** `d-none`을 제거합니다.
에러 발생 시에만 `onerror`로 다시 숨깁니다.

```javascript
// 수정된 코드
if (comment.image_url) {
  const imageContainer = card.querySelector('.comment-image-container');
  const imageEl = card.querySelector('.comment-image');

  // 에러 핸들러만 설정 (로드 실패 시 숨김)
  imageEl.onerror = () => {
    console.error('이미지 로드 실패:', comment.image_url);
    imageContainer.classList.add('d-none');
  };

  // src 설정 및 즉시 표시 (onload 이벤트에 의존하지 않음)
  imageEl.src = comment.image_url;
  imageContainer.classList.remove('d-none');
}
```

### 적용 파일
- `views/schedules/community.ejs` - 골프일정 톡톡 (댓글/대댓글)
- `views/community/list.ejs` - 일상톡톡 (게시글)

### 디버깅 방법
콘솔에서 이미지 컨테이너 상태 확인:
```javascript
document.querySelectorAll('.comment-image-container').forEach((el, i) => {
  const img = el.querySelector('img');
  console.log(i, el.classList.contains('d-none'), img?.src);
});
```

### 관련 개념
- **DocumentFragment**: 메모리상에만 존재하는 가벼운 DOM 컨테이너
- **Template Element**: HTML5의 `<template>` 태그, 내용이 즉시 렌더링되지 않음
- **onload 이벤트 타이밍**: 이미지가 실제 DOM에 있어야 정상 발생

---

## 11. 커뮤니티 입력창(Textarea) 크기 문제

### 증상
- 커뮤니티 게시글/댓글 입력창이 너무 좁아서 글 작성이 불편함
- 모바일에서 특히 입력 공간이 부족함
- 일상톡톡과 일정>커뮤니티 입력창 크기가 서로 다름

### 원인
1. textarea의 `rows` 속성이 너무 작게 설정됨 (예: rows="2")
2. `min-height` CSS 값이 충분하지 않음
3. 여러 페이지에서 입력창 크기가 일관되지 않음

### 해결 방법

#### 11.1 적절한 rows와 min-height 설정

**수정 대상 파일:**
- `views/community/list.ejs` - 일상톡톡
- `views/schedules/community.ejs` - 일정>커뮤니티

**권장 설정값:**

| 입력창 유형 | rows | min-height | 용도 |
|------------|------|------------|------|
| 메인 입력창 | 10 | 240px | 게시글/댓글 작성 |
| 수정 입력창 | 8 | 180px | 게시글/댓글 수정 |
| 답글 입력창 | 4 | 100px | 대댓글/답글 작성 |

**코드 예시:**
```html
<!-- 메인 입력창 -->
<textarea class="form-control mb-2"
          rows="10"
          style="resize: vertical; min-height: 240px; font-size: 1rem; line-height: 1.7;">
</textarea>

<!-- 수정 입력창 -->
<textarea class="form-control edit-input mb-2"
          rows="8"
          style="resize: vertical; min-height: 180px; font-size: 0.9rem; line-height: 1.5;">
</textarea>

<!-- 답글 입력창 -->
<textarea class="form-control reply-input mb-2"
          rows="4"
          style="resize: vertical; min-height: 100px; font-size: 0.85rem; line-height: 1.5;">
</textarea>
```

#### 11.2 일관된 크기 유지

**중요:** 일상톡톡과 일정>커뮤니티 두 페이지의 입력창 크기를 동일하게 유지해야 함.

**체크 포인트:**
- 메인 게시글/댓글 입력창
- 수정 폼의 textarea
- 답글/대댓글 입력창

#### 11.3 resize 속성 설정

```css
/* 권장: 세로 방향으로만 크기 조절 가능 */
resize: vertical;

/* 크기 조절 불가 - 사용 지양 */
resize: none;
```

### 주의사항

1. **rows만 변경하면 안 됨**: min-height도 함께 조정해야 실제 높이가 변경됨
2. **모바일 테스트 필수**: 모바일에서 키보드가 올라왔을 때 입력창이 가려지지 않는지 확인
3. **과도한 크기 지양**: 너무 크면 다른 콘텐츠가 밀려서 사용성 저하

### 크기 조정 히스토리

| 날짜 | rows | min-height | 비고 |
|------|------|------------|------|
| 초기 | 2 | - | 너무 좁음 |
| 1차 수정 | 20 | 480px | 너무 큼 |
| 2차 수정 | 10 | 240px | 적정 크기 (현재) |

---

## 12. 성능 최적화 마이그레이션 (캐싱 레이어)

### 개요

2026-01-30 적용된 성능 최적화 마이그레이션입니다.
API 호출 최소화와 응답 속도 향상을 위한 다층 캐싱 전략을 구현했습니다.

### 변경된 파일

| 파일 | 변경 내용 |
|------|----------|
| `models/cache.js` | 신규 - 서버 사이드 캐시 매니저 |
| `routes/traffic.js` | 교통 API 캐싱 (5분 TTL) |
| `models/weather.js` | 날씨 API 캐싱 (30분 TTL) |
| `routes/schedules.js` | URL 미리보기 캐싱 (1시간 TTL) |
| `routes/community.js` | URL 미리보기 캐싱 (1시간 TTL) |
| `models/database.js` | MongoDB 증분 캐시 업데이트 |
| `public/sw.js` | Service Worker 전략 개선 (v17) |
| `public/js/main.js` | 클라이언트 캐싱 유틸리티 |

---

### 12.1 서버 사이드 캐시 매니저 (models/cache.js)

#### 기능
- TTL 기반 메모리 캐싱
- 자동 만료 처리
- 캐시 통계 (hit/miss율)
- 패턴 기반 캐시 무효화

#### 사용법

```javascript
const { cacheManager, TTL } = require('../models/cache');

// 기본 사용
cacheManager.set('key', data, TTL.FIVE_MINUTES);
const data = cacheManager.get('key');

// getOrSet 패턴 (캐시 없으면 자동 생성)
const data = await cacheManager.getOrSet('key', async () => {
  return await fetchDataFromAPI();
}, TTL.THIRTY_MINUTES);

// 패턴 기반 삭제
cacheManager.deleteByPattern('weather_');  // weather_로 시작하는 모든 캐시 삭제

// 통계 조회
console.log(cacheManager.getStats());
// { hits: 150, misses: 20, sets: 25, deletes: 5, size: 20, hitRate: '88.24%' }
```

#### TTL 상수

```javascript
const TTL = {
  ONE_MINUTE: 60 * 1000,
  FIVE_MINUTES: 5 * 60 * 1000,
  TEN_MINUTES: 10 * 60 * 1000,
  THIRTY_MINUTES: 30 * 60 * 1000,
  ONE_HOUR: 60 * 60 * 1000,
  ONE_DAY: 24 * 60 * 60 * 1000
};
```

---

### 12.2 교통 API 캐싱 (routes/traffic.js)

#### 변경 전
```javascript
// 매 요청마다 카카오 API 6회 호출
router.get('/duration', async (req, res) => {
  for (const route of routes) {
    await fetch(kakaoMobilityAPI);  // 6회 반복
  }
});
```

#### 변경 후
```javascript
// 5분간 캐시 유지, 캐시 히트 시 API 호출 생략
router.get('/duration', async (req, res) => {
  const cached = cacheManager.get('traffic_duration');
  if (cached) {
    return res.json({ ...cached, cached: true });
  }

  // API 호출 후 캐시 저장
  cacheManager.set('traffic_duration', result, TTL.FIVE_MINUTES);
});
```

#### 효과
- 카카오 API 호출 **90% 감소**
- 응답 시간: 2초 → 즉시 (캐시 히트 시)

---

### 12.3 날씨 API 캐싱 (models/weather.js)

#### 캐시 키
- 일일 날씨: `weather_${골프장명}_${날짜}`
- 주간 예보: `weather_weekly_${골프장명}`

#### 효과
- Open-Meteo API 호출 **95% 감소**
- 동일 골프장 날씨 30분간 캐시

---

### 12.4 URL 미리보기 캐싱

#### 캐시 키
```javascript
const urlHash = crypto.createHash('md5').update(url).digest('hex').substring(0, 16);
const cacheKey = `url_preview_${urlHash}`;
```

#### 효과
- 동일 URL 재요청 시 즉시 응답 (8초 → 0초)
- 외부 서버 부하 감소

---

### 12.5 MongoDB 증분 캐시 최적화

#### 변경 전
```javascript
// INSERT/UPDATE 시 전체 컬렉션 다시 로드
await this.initMongoCache();  // 모든 데이터 재조회
```

#### 변경 후
```javascript
// INSERT: 새 레코드만 추가
this.mongoCache[table].push(insertedDoc);

// UPDATE: 해당 레코드만 수정
const index = this.mongoCache[table].findIndex(r => r.id === id);
this.mongoCache[table][index] = updatedDoc;

// DELETE: 해당 레코드만 제거 (기존과 동일)
this.mongoCache[table] = this.mongoCache[table].filter(r => r.id !== id);
```

#### 효과
- 데이터 변경 시 응답 시간 **70% 단축**
- 불필요한 MongoDB 조회 감소

---

### 12.6 Service Worker 전략 개선 (v17)

#### 캐시 전략

| 리소스 유형 | 전략 | 설명 |
|------------|------|------|
| 정적 파일 (.css, .js, .svg) | **Cache-First** | 캐시 우선, 없으면 네트워크 |
| API (/api/weather, /api/traffic) | **Stale-While-Revalidate** | 캐시 즉시 반환 + 백그라운드 갱신 |
| 페이지 (HTML) | **Network-First** | 네트워크 우선, 실패 시 캐시 |

#### 버전 업데이트
```javascript
const CACHE_NAME = 'n2golf-v17';  // v16 → v17
```

#### Stale-While-Revalidate 동작
1. 캐시에 데이터가 있으면 **즉시 반환** (체감 속도 향상)
2. **백그라운드에서** 네트워크 요청으로 캐시 갱신
3. 다음 요청 시 갱신된 데이터 제공

---

### 12.7 클라이언트 캐싱 유틸리티 (main.js)

#### 함수

```javascript
// 캐시된 API 호출
const data = await cachedApiCall('/api/members', CLIENT_CACHE_TTL.MEDIUM);

// 캐시 무효화 (데이터 변경 후)
invalidateCache('/api/members');

// 전체 캐시 삭제
clearClientCache();

// Debounce (검색 입력 등)
const debouncedSearch = debounce(handleSearch, 300);

// Throttle (스크롤 이벤트 등)
const throttledScroll = throttle(handleScroll, 1000);
```

#### TTL 상수

```javascript
const CLIENT_CACHE_TTL = {
  SHORT: 60 * 1000,       // 1분
  MEDIUM: 5 * 60 * 1000,  // 5분
  LONG: 30 * 60 * 1000    // 30분
};
```

---

### 12.8 캐시 관련 트러블슈팅

#### 증상: 데이터 변경이 반영 안 됨

**원인**: 캐시된 데이터가 아직 유효
**해결**:
```javascript
// 서버 사이드: 관련 캐시 무효화
cacheManager.deleteByPattern('weather_');

// 클라이언트: 관련 캐시 무효화
invalidateCache('/api/weather');
```

#### 증상: Service Worker 변경사항 미반영

**해결**:
1. `public/sw.js`의 `CACHE_NAME` 버전 증가 (v17 → v18)
2. 배포 후 브라우저 캐시 삭제
```javascript
// 콘솔에서 실행
navigator.serviceWorker.getRegistrations()
  .then(regs => regs.forEach(r => r.unregister()))
  .then(() => location.reload())
```

#### 증상: API 응답에 cached: true가 표시됨

**의미**: 캐시에서 반환된 응답
**확인 방법**:
```json
{
  "success": true,
  "data": { ... },
  "cached": true,
  "cacheExpiresIn": "287초"
}
```

---

### 12.9 성능 측정 결과

#### API 호출 감소

| API | 변경 전 (일) | 변경 후 (일) | 감소율 |
|-----|-------------|-------------|--------|
| 교통 API (카카오) | ~600회 | ~60회 | **90%↓** |
| 날씨 API (Open-Meteo) | ~500회 | ~25회 | **95%↓** |
| URL 미리보기 | 무제한 | 캐시 히트 | **대폭 감소** |

#### 응답 시간 개선

| 기능 | 변경 전 | 변경 후 (캐시 히트) |
|------|---------|-------------------|
| 교통 정보 조회 | 2~3초 | 즉시 |
| 날씨 정보 조회 | 1~2초 | 즉시 |
| URL 미리보기 | 3~8초 | 즉시 |
| 정적 파일 로드 | 네트워크 | 로컬 캐시 |

---

### 12.10 주의사항

1. **캐시 TTL 조정 시 주의**
   - 너무 길면 오래된 데이터 표시
   - 너무 짧으면 캐싱 효과 감소

2. **데이터 변경 시 캐시 무효화**
   - 관련 캐시를 명시적으로 삭제해야 함

3. **Service Worker 버전 관리**
   - 변경 시 반드시 버전 번호 증가
   - 사용자에게 캐시 삭제 안내 필요할 수 있음

4. **메모리 사용량**
   - 캐시 크기가 커지면 메모리 사용량 증가
   - 필요시 `cacheManager.clear()` 호출

---

## 13. CDN 캐시로 인한 다른 사용자 정보 노출 (보안)

### 증상
- 박병철로 로그인했는데 홈 화면에 이건영의 이름과 개인 통계가 표시됨
- 다른 사용자가 먼저 접속한 페이지가 자신에게도 동일하게 보임
- 로그아웃 후 재로그인해도 동일한 문제 발생

### 원인
`app.js`의 Vercel CDN 캐싱 미들웨어에서 **사용자별 콘텐츠가 포함된 페이지**에 CDN 캐시를 설정한 것이 원인.

```javascript
// 문제의 코드 (app.js)
if (p === '/') {
  res.setHeader('Vercel-CDN-Cache-Control', 's-maxage=600, stale-while-revalidate=60');
  // 홈페이지를 10분간 CDN에 캐시 → 첫 접속자의 HTML이 모든 사용자에게 제공됨
}
```

**동작 원리:**
1. 이건영이 홈페이지(`/`) 접속 → Vercel CDN이 이건영의 HTML을 10분간 캐시
2. 박병철이 홈페이지(`/`) 접속 → CDN이 이건영의 캐시된 HTML을 반환
3. 박병철에게 이건영의 이름, 개인 통계가 표시됨

### 영향 범위

| 페이지 | 사용자별 콘텐츠 | 위험도 |
|--------|----------------|--------|
| `/` (홈) | 사용자 이름, 라운드 통계, 최근 스코어 | **높음** |
| `/members` | 회원 목록 (동일 데이터이나 권한별 차이) | 중간 |
| `/finance` | 자금 내역 (관리자 전용 기능 포함) | 중간 |
| `/reservations` | 예약 내역 | 중간 |
| `/schedules/:id` | 일정 상세 (예약 상태 등) | 낮음 |

### 해결 방법

**app.js CDN 캐싱 미들웨어 수정:**
```javascript
// 사용자별 콘텐츠가 포함된 페이지는 CDN 캐시 금지 (보안)
if (p === '/' || p.startsWith('/members') || p.startsWith('/reservations') || p.startsWith('/finance')) {
  res.setHeader('Vercel-CDN-Cache-Control', 's-maxage=0');
} else if (p.match(/^\/schedules\/\d+$/)) {
  res.setHeader('Vercel-CDN-Cache-Control', 's-maxage=0');
} else if (p.startsWith('/schedules/community')) {
  res.setHeader('Vercel-CDN-Cache-Control', 's-maxage=120, stale-while-revalidate=30');
} else if (p.startsWith('/schedules')) {
  res.setHeader('Vercel-CDN-Cache-Control', 's-maxage=300, stale-while-revalidate=60');
}
```

### CDN 캐시 적용 기준

| 조건 | CDN 캐시 가능 여부 | 이유 |
|------|-------------------|------|
| 로그인 사용자별 다른 콘텐츠 | **불가** (`s-maxage=0`) | 개인정보 노출 위험 |
| 실시간 변경이 중요한 페이지 | **불가** (`s-maxage=0`) | 오래된 데이터 표시 |
| 모든 사용자에게 동일한 콘텐츠 | 가능 | 일정 목록, 커뮤니티 등 |
| 외부 API 응답 | 가능 | 날씨, 교통 등 |

### 주의사항

1. **SSR(서버사이드 렌더링) + CDN 캐시 = 위험**: EJS 템플릿에서 `req.session.user` 데이터를 HTML에 직접 포함하므로, CDN이 이 HTML을 캐시하면 다른 사용자에게 노출됨
2. **SPA(React 등)와 다름**: SPA는 API로 데이터를 받아 클라이언트에서 렌더링하므로 CDN 캐시가 안전하지만, SSR은 HTML 자체에 사용자 데이터가 포함됨
3. **Vercel CDN의 `Set-Cookie` 자동 스킵**: Vercel CDN은 응답에 `Set-Cookie` 헤더가 있으면 캐시하지 않지만, **이미 로그인된 사용자의 요청**은 `Set-Cookie`가 없을 수 있어 캐시됨

---

## 14. 회원 상태 수정 후 화면 미반영

### 증상
- 관리자가 회원 정보 수정 폼에서 상태를 "탈퇴"로 변경하고 저장
- 저장 후 리다이렉트된 상세 페이지에서 여전히 "활동"으로 표시
- MongoDB에는 정상적으로 `inactive`로 저장되어 있음

### 원인
Vercel 서버리스 환경에서 **POST(수정)와 GET(상세 조회) 요청이 다른 인스턴스에서 처리**됨.

```
[인스턴스 A] POST /members/76/edit → MongoDB 업데이트 + 자체 캐시 갱신
                  ↓ redirect
[인스턴스 B] GET /members/76 → 자체 캐시에서 조회 → 이전 데이터(active) 반환
```

추가로 CDN 캐시(`s-maxage=300`)가 이전 페이지를 5분간 유지하는 문제도 존재.

### 해결 방법

**1단계: 회원 상세/수정 GET 라우트에서 캐시 강제 새로고침 (routes/members.js)**
```javascript
// 회원 상세 페이지
router.get('/:id', requireAuth, async (req, res) => {
  // 최신 데이터 보장을 위해 캐시 새로고침
  if (db.refreshCache) {
    await db.refreshCache('members');
  }
  // ... 기존 로직
});

// 회원 수정 페이지
router.get('/:id/edit', requireAuth, requireAdmin, async (req, res) => {
  if (db.refreshCache) {
    await db.refreshCache('members');
  }
  // ... 기존 로직
});
```

**2단계: CDN 캐시 비활성화 (app.js)**
```javascript
// 회원 페이지는 CDN 캐시 사용하지 않음
if (p.startsWith('/members')) {
  res.setHeader('Vercel-CDN-Cache-Control', 's-maxage=0');
}
```

### 적용 대상
이 패턴은 데이터 변경 후 즉시 반영이 필요한 모든 페이지에 적용:
- `/members/:id` - 회원 상세
- `/members/:id/edit` - 회원 수정 폼
- `/reservations` - 예약 목록
- `/schedules/:id` - 일정 상세

---

## 15. 일정 상태가 "오픈전"으로 표시 (Cron 실행 후에도)

### 증상
- Cron Job이 정상 실행되어 MongoDB에서 일정 상태가 `open`으로 변경됨
- Vercel 로그에서도 Cron 실행 성공 확인 (`푸시 발송: 2/3 성공`)
- 하지만 일정 상세 페이지에서 "오픈전" 표시, "아직 예약이 오픈되지 않았습니다" 메시지 노출
- 예약 버튼이 비활성화되어 사용자가 예약할 수 없음

### 원인
일정 목록 페이지(`/schedules`)에 `s-maxage=300` (5분 CDN 캐시)가 설정되어 있고, 일정 상세 페이지(`/schedules/:id`)에도 동일한 캐시가 적용됨.

Cron이 09:00에 상태를 변경해도, CDN에 캐시된 이전 페이지(status: pending)가 최대 5분간 제공됨.

```
09:00:00  Cron 실행 → MongoDB status: pending → open
09:00:01  사용자 접속 → CDN 캐시 반환 (status: pending) → "오픈전" 표시
09:05:00  CDN 캐시 만료 → 서버에서 새 HTML 렌더링 (status: open) → "예약하기" 표시
```

### 해결 방법

**일정 상세 페이지 CDN 캐시 비활성화 (app.js):**
```javascript
// 일정 상세 페이지는 예약/상태 변경 실시간 반영
if (p.match(/^\/schedules\/\d+$/)) {
  res.setHeader('Vercel-CDN-Cache-Control', 's-maxage=0');
}
```

**주의:** `/schedules` (목록)는 캐시 유지 가능하나, `/schedules/:id` (상세)는 비활성화 필수.

### CDN 캐시 경로별 설정 최종 정리

| 경로 패턴 | s-maxage | 이유 |
|-----------|----------|------|
| `/` | 0 | 사용자별 콘텐츠 (13번 참고) |
| `/members/**` | 0 | 실시간 반영 필요 (14번 참고) |
| `/reservations/**` | 0 | 실시간 반영 필요 |
| `/finance/**` | 0 | 사용자별 콘텐츠 |
| `/schedules/:id` | 0 | 예약/상태 실시간 반영 |
| `/schedules/community` | 120초 | 공용 콘텐츠, 실시간성 낮음 |
| `/schedules` (목록) | 300초 | 공용 콘텐츠 |
| `/api/weather`, `/api/traffic` | 300초 | 외부 API, 변경 빈도 낮음 |

---

## 16. 예약 신청시간이 UTC로 표시

### 증상
- 김선영이 오전 9시 5분에 예약 신청
- 일정 상세 페이지의 예약자 목록에서 신청시간이 `02/23 00:05`로 표시
- 실제 시간보다 9시간 이른 시간으로 보임

### 원인
`views/schedules/detail.ejs`에서 `applied_at` 필드를 포맷팅할 때 **타임존 변환 없이** 출력.

MongoDB에 저장된 `applied_at`은 UTC 시간 (`2026-02-23T00:05:00.000Z` = KST 09:05).
dayjs의 `.format()`은 기본적으로 UTC 기준으로 출력.

```javascript
// 문제의 코드 (views/schedules/detail.ejs)
<td><small><%= moment(r.applied_at).format('MM/DD HH:mm') %></small></td>
// 출력: 02/23 00:05 (UTC)
```

### 해결 방법

```javascript
// 수정 후
<td><small><%= moment(r.applied_at).tz('Asia/Seoul').format('MM/DD HH:mm') %></small></td>
// 출력: 02/23 09:05 (KST)
```

### dayjs 타임존 설정 확인

`app.js`에서 dayjs 플러그인이 로드되어 있어야 함:
```javascript
const utc = require('dayjs/plugin/utc');
const timezone = require('dayjs/plugin/timezone');
dayjs.extend(utc);
dayjs.extend(timezone);
```

EJS 템플릿에서는 `res.locals.moment = dayjs`로 매핑되어 `moment()` 형태로 사용.

### 타임존 적용이 필요한 경우 vs 불필요한 경우

| 필드 | 형식 | 타임존 변환 | 이유 |
|------|------|------------|------|
| `applied_at` | `2026-02-23T00:05:00.000Z` (ISO) | **필요** (`.tz('Asia/Seoul')`) | UTC로 저장된 타임스탬프 |
| `created_at` | `2026-02-23T00:05:00.000Z` (ISO) | **필요** (`.tz('Asia/Seoul')`) | UTC로 저장된 타임스탬프 |
| `play_date` | `2026-03-14` (날짜 문자열) | **불필요** | 시간 정보 없는 날짜 문자열 |
| `income_date` | `2026-02-01` (날짜 문자열) | **불필요** | 시간 정보 없는 날짜 문자열 |

### 진단 방법
1. MongoDB에서 해당 필드 값 확인: UTC 타임스탬프인지 날짜 문자열인지 구분
2. UTC 타임스탬프 (`...T...Z` 형식)이면 `.tz('Asia/Seoul')` 필수
3. 날짜 문자열 (`YYYY-MM-DD` 형식)이면 타임존 변환 불필요

---

## 17. 회원 비밀번호 미설정 (로그인 불가)

### 증상
- 특정 회원이 올바른 비밀번호(1234)로 로그인 시도해도 "이름 또는 비밀번호가 일치하지 않습니다" 에러
- 다른 회원들은 정상 로그인 가능

### 원인
해당 회원의 MongoDB 문서에 `password_hash` 필드가 없음.

```javascript
// routes/auth.js 로그인 로직
const isValid = bcrypt.compareSync(password, member.password_hash || '');
// password_hash가 undefined → '' → bcrypt 비교 시 항상 false
```

### 진단 방법

**MongoDB에서 확인:**
```javascript
// 비밀번호 없는 회원 조회
node -e "
require('dotenv').config({ path: '.env.local' });
const { MongoClient } = require('mongodb');
async function check() {
  const client = new MongoClient(process.env.MONGODB_URI);
  await client.connect();
  const db = client.db();
  const noPassword = await db.collection('members').find({
    status: 'active',
    password_hash: { \$exists: false }
  }).toArray();
  console.log('비밀번호 없는 활동 회원:', noPassword.length, '명');
  noPassword.forEach(m => console.log(' -', m.name));
  await client.close();
}
check();
"
```

### 해결 방법

**개별 회원 비밀번호 설정:**
```javascript
const bcrypt = require('bcryptjs');
const hash = bcrypt.hashSync('1234', 10);
await db.collection('members').updateOne(
  { name: '회원이름' },
  { $set: { password_hash: hash } }
);
```

### 발생 원인 추정
- 회원 등록 시 비밀번호 설정 단계를 거치지 않은 경우
- 데이터 마이그레이션 시 `password_hash` 필드가 누락된 경우
- 관리자가 직접 MongoDB에 회원을 추가하면서 비밀번호 필드를 빠뜨린 경우

### 예방 조치
- 회원 등록 시 `password_hash` 필드 필수 검증
- 주기적으로 `password_hash` 없는 회원 점검

---

## 18. 일상톡톡 동영상 업로드 오류 (Safari / Vercel 본문 한도)

### 증상
- 동영상을 여러 개 올리다 Safari에 `The string did not match the expected pattern` 알림
- 또는 업로드 후 JSON 파싱 오류

### 원인
1. **Vercel 서버리스**는 요청 본문이 **약 4.5MB**를 넘으면 게이트웨이에서 차단(413). 동영상·고해상도 사진은 이 한도를 쉽게 넘김.
2. 차단 응답이 JSON이 아닐 때 클라이언트가 `response.json()`만 호출하면 WebKit에서 위와 같은 메시지가 나올 수 있음.

### 해결 (현재 코드)
- **약 4MB 초과** 또는 **동영상**은 브라우저가 **Cloudinary**로 직접 업로드(`CLOUDINARY_CLOUD_NAME` 필요). 게시글에는 `res.cloudinary.com` URL만 저장해 Vercel 본문 한도를 피함.
- **4MB 미만** 이미지 등은 기존처럼 서버 `GridFS`(MongoDB) 업로드 유지.
- Cloudinary **unsigned preset**에 **video** 업로드가 허용돼 있어야 함(대시보드 Upload presets).

### 참고
- [Vercel: Body size limit](https://vercel.com/kb/guide/how-to-bypass-vercel-body-size-limit-serverless-functions)

---

## 19. 홈 총잔액·이번 달 지출이 `data/n2golf.json`과 다름 / 이번 달 지출 0원

### 증상
- 로컬 JSON을 수정했는데 배포 앱 숫자가 다름
- 이번 달 지출이 0원으로만 보임

### 원인
1. **Vercel·Atlas**는 `data/n2golf.json`을 쓰지 않고 **MongoDB**를 사용합니다. JSON만 고치면 **반드시** `scripts/sync-bank-transactions-to-mongodb.js` 등으로 DB를 갱신해야 합니다.
2. (수정됨) 홈의 "이번 달"이 **UTC `toISOString()`** 기준이면 한국 월초에 한 달 어긋날 수 있어, `Asia/Seoul` 기준으로 계산합니다 (`routes/index.js`).

### 해결
```bash
MONGODB_URI="mongodb+srv://..." node scripts/sync-bank-transactions-to-mongodb.js
```

### (2026-04) 자금 현황 상단 숫자 ≠ 카테고리 합
**원인:** `routes/finance.js`에서 총 수입·총 지출·총 잔액을 **필터 없이 전 기간 합**으로 계산하고, 카테고리·차트만 **선택 연도**로 걸어 숫자가 어긋남.

**조치:** 총 수입·총 지출은 선택 연·월과 동일 조건으로 집계하고, **누적 잔액**만 전체 입출금 차이로 표시. 대시보드는 `getTableAsync`로 최신 DB를 읽음.

### (2026-04) 모바일 출금·입금 목록에서 금액·합계가 안 보임
**원인:** `public/css/style.css`에서 `.desktop-table`을 **항상 표시**하고 `.mobile-card-list`를 **항상 숨기도록** `!important`가 걸려, 좁은 화면에서도 가로 스크롤 테이블만 보임. `min-width: 600px` 때문에 **금액·합계 열이 화면 밖**으로 밀림.

**조치:** `max-width: 768px`에서 데스크톱 테이블을 숨기고 카드 목록을 표시. 입·출금 라우트는 `getTableAsync`로 최신 데이터를 읽고, 금액 합계는 `Number()`로 집계. SW 캐시 버전 갱신(`public/sw.js`).

---

## 20. 회원 목록 모바일 카드 구조 깨짐 (골프채 이미지/선 표시, 잘못된 링크 이동)

### 증상
- 모바일 회원 목록에서 카드 사이에 골프채 모양의 선(타임라인)이 표시됨
- 박병철 카드를 클릭하면 박동국 상세 페이지로 이동
- 평균 타수 배지가 다음 회원 카드 이름 위에 붙어 보임
- 강동식 카드에 `>` 화살표와 footer가 보이지 않고, 강애련 카드 위에 독립 행으로 표시

### 원인 1: `<a>` 태그의 기본 `display: inline`
`mobile-card-item`에 `display` 속성이 없어 `<a>` 태그가 `inline`으로 동작.  
`<a>` 안에 `<div>` 블록 요소들이 있으면 브라우저가 구조를 분리하여 `item-footer`가 다음 카드 앞에 독립 행으로 렌더링됨.

### 원인 2: `<a>` 안의 `<h3>` 블록 요소
기존 코드에서 `<a>` 태그 안에 `<h3>` 태그를 사용. HTML 파서가 컨텍스트에 따라 `<a>` 링크 영역을 강제 분리하여 `item-footer`의 화살표(>)가 이전 카드 링크에 연결됨.

### 원인 3: SW(Service Worker) HTML 페이지 캐싱
`networkFirst` 함수에서 HTML 페이지를 캐시에 저장하여, 이전 버전의 HTML이 캐시에 고착되어 계속 표시됨.

### 해결 방법

**수정 1: `display: block` 추가 (`public/css/style.css`)**
```css
.mobile-card-item {
  display: block;   /* 추가 */
  background: ...;
}
```

**수정 2: `<h3>` → `<div>` 교체 (`views/members/list.ejs`)**
```html
<!-- 수정 전 -->
<h3 class="item-title">이름</h3>
<!-- 수정 후 -->
<div class="item-title">이름</div>
```

**수정 3: SW HTML 캐싱 제거 (`public/sw.js`)**
```javascript
// 수정 전: networkFirst가 HTML을 캐시에 저장
async function networkFirst(request) {
  const response = await fetch(request);
  if (response.status === 200) {
    const cache = await caches.open(CACHE_NAME);
    cache.put(request, response.clone());  // ← HTML 캐싱 원인
  }
  return response;
}

// 수정 후: HTML은 캐시하지 않음
async function networkFirst(request) {
  try {
    return await fetch(request);
  } catch (error) {
    return new Response('오프라인 상태입니다.', { status: 503 });
  }
}
```

### 예방 방법
- `<a>` 태그를 카드 컨테이너로 사용할 때는 반드시 `display: block` 명시
- `<a>` 안에 블록 요소(`<h1>`~`<h6>`, `<div>` 등) 중 헤딩 태그는 사용 지양
- SW의 `networkFirst`에서 HTML 페이지는 캐시하지 않도록 설정

---

## 21. 라운딩 결과 순위 테이블 스코어 컬럼 스와이프 필요

### 증상
라운딩 결과 순위 탭에서 순위/성별/이름/스코어 4개 컬럼이 균등 분배되어 스코어 컬럼이 화면 밖으로 밀림. 스코어를 보려면 가로 스와이프 필요.

### 원인
`<table>` 기본 레이아웃에서 컬럼 너비 미지정 시 브라우저가 콘텐츠 기준으로 균등 분배.

### 해결 방법

**`views/schedules/results.ejs` 수정 - `<colgroup>` 추가**
```html
<table class="table table-hover mb-0 result-table" style="table-layout: fixed;">
  <colgroup>
    <col style="width: 52px;">   <!-- 순위 -->
    <col style="width: 44px;">   <!-- 성별 -->
    <col>                         <!-- 이름: 나머지 공간 -->
    <col style="width: 60px;">   <!-- 스코어 -->
  </colgroup>
  ...
</table>
```

`table-layout: fixed`와 `<colgroup>`으로 순위/성별/스코어 너비를 고정하고 이름이 남은 공간을 모두 차지하게 함.

---

## 빠른 진단 체크리스트 (종합)

### CDN 캐시 관련 문제
1. [ ] 다른 사용자의 정보가 보이는가? → CDN 캐시 비활성화 (`s-maxage=0`)
2. [ ] 데이터 변경 후 이전 페이지가 보이는가? → CDN 캐시 비활성화
3. [ ] Cron 실행 후에도 이전 상태가 보이는가? → 해당 경로 CDN 캐시 비활성화
4. [ ] 해당 페이지에 사용자별 콘텐츠가 있는가? → CDN 캐시 절대 금지

### 시간 표시 문제
1. [ ] 시간이 9시간 빠르게 표시되는가? → UTC→KST 변환 누락 (`.tz('Asia/Seoul')` 추가)
2. [ ] 해당 필드가 ISO 타임스탬프인가? (`...T...Z`) → 타임존 변환 필요
3. [ ] 해당 필드가 날짜 문자열인가? (`YYYY-MM-DD`) → 타임존 변환 불필요

### 로그인 문제
1. [ ] 특정 회원만 로그인 안 되는가? → `password_hash` 필드 존재 여부 확인
2. [ ] 비밀번호 변경 후 로그인 안 되는가? → `refreshCache('members')` 호출 여부 확인
3. [ ] 모든 회원이 로그인 안 되는가? → MongoDB 연결 상태 확인

---

---

## 20. iOS Safari vCard 연락처 저장 안 됨

### 증상
- 휴대폰 번호 터치 → 연락처 저장 클릭 시 저장이 안 되거나 모달만 닫힘
- iOS 연락처 화면에서 "이름 추가" 상태로 이름이 비어있음
- 체크버튼을 눌러도 반응 없음

### 원인
1. `<a>` 태그 안에 `<a>` 태그 중첩 → HTML 규격 위반으로 브라우저가 태그 강제 분리
2. iOS Safari는 `Blob URL + a.download`, `data: URI + window.location.href` 방식 모두 차단
3. Bootstrap 모달 안의 `<a>` 클릭이 모달 dismiss로 처리됨
4. vCard `N:` 필드를 `N:성;이름;;;`으로 분리하면 iOS가 이름을 별도 필드로 인식해 "이름 추가" 표시

### 해결
1. 서버에 `/members/:id/vcard` GET 엔드포인트 추가 → `Content-Type: text/vcard`, `Content-Disposition: attachment`로 응답
2. 연락처 저장 버튼을 `<a href="/members/:id/vcard">` 직접 링크로 변경 (모달 제거)
3. vCard `N:` 필드를 `N:강희령;;;;` (풀네임 통째로) 방식으로 변경
4. 클릭 시 2초 딜레이 후 페이지 이동 → 그 사이 토스트로 "허용 후 새로운 연락처 등록 클릭" 안내
5. `<a>` 중첩 제거 → `<span onclick>` 방식으로 전화/저장 링크 처리

### iOS 연락처 저장 최종 흐름
1. `👤+` 아이콘 클릭 → 토스트 표시 (2초)
2. `/members/:id/vcard` 이동 → iOS "연락처 카드 다운로드 허용?" 팝업
3. **허용** → 연락처 미리보기 화면
4. **새로운 연락처 등록** → 저장 완료

---

## 21. 회원 목록 수 불일치 (JSON 캐시 vs MongoDB)

### 증상
- 회원 목록 화면에 82명 표시, 실제 MongoDB에는 116명

### 원인
- `routes/members.js`의 회원 목록 라우터가 `db.getTable('members')` (앱 시작 시 로드한 JSON 캐시) 사용
- 앱 배포 이후 MongoDB에 추가된 회원이 캐시에 반영되지 않음

### 해결
```javascript
// 변경 전
let members = db.getTable('members').filter(m => !m.is_admin);

// 변경 후
const allMembers = await db.getTableAsync('members');
let members = allMembers.filter(m => !m.is_admin);
```

---

## 20. 홈화면 라운드 기록에 당일 경기 결과가 나오지 않음

### 증상
- 당일 경기 결과를 등록했는데 홈화면 라운드 기록 카드에 이전 경기 결과가 표시됨

### 원인
- `routes/index.js`에서 완료 일정 필터 조건이 `s.play_date < today` (strict less than)로 되어 있어 당일 경기가 제외됨

### 해결
```javascript
// 변경 전
const completedSchedules = schedules.filter(s => s.has_result && s.play_date < today);

// 변경 후
const completedSchedules = schedules.filter(s => s.has_result && s.play_date <= today);
```

---

## 21. 라운딩 결과를 잘못된 일정에 등록한 경우 원복 방법

### 증상
- OCR 사진 업로드로 A일정에 B일정 결과를 잘못 등록

### 해결 (MongoDB 직접 삭제)
```javascript
// round_results 삭제
await db.collection('round_results').deleteMany({ schedule_id: 잘못된일정ID });

// schedules has_result 및 scorecard_images 초기화
await db.collection('schedules').updateOne(
  { id: 잘못된일정ID },
  { $set: { has_result: false, scorecard_images: [] } }
);
```

---

## 2026-05-26

### 문제: 스코어 등록 후 회원정보 참가이력에 누락되는 선수 발생

**증상**: 스코어는 등록됐는데 회원정보 > 참가이력 화면에 해당 라운딩이 표시되지 않음

**원인**: 회원정보 참가이력은 `reservations(confirmed)` 기반으로 조회. 스코어 등록 시 예약 데이터가 없는 참가자는 이력 누락

**해결**: `POST /:id/results` 핸들러에 예약 자동 동기화 추가
```javascript
// 결과 등록 후 예약 없는 참가자 자동 생성
const existingReservations = await db.getTableAsync('reservations');
for (const r of results) {
  const member = members.find(m => m.name === r.member_name);
  const alreadyReserved = existingReservations.find(
    rv => Number(rv.schedule_id) === scheduleId && Number(rv.member_id) === member.id
  );
  if (!alreadyReserved) {
    await db.insert('reservations', { schedule_id: scheduleId, member_id: member.id, status: 'confirmed' });
  }
}
```

---

### 문제: 홈 라운드 카드에서 싱글 달성자에게 "싱글이 머지않았어요" 멘트 표시

**증상**: 78타를 친 선수(이미 싱글)에게 "이 페이스면 싱글이 머지않았어요" 멘트 출력

**원인**: `muchBetter`(5타 이상 감소) 조건을 먼저 체크하여 싱글 달성 여부를 고려하지 않음

**해결**: `getComment()` / `getUniqueComment()` 함수에서 79타 이하 체크를 최우선 조건으로 추가
```javascript
function getComment(score, prevAvg, prevLast) {
  if (score <= 79) return singleComments[...]; // 싱글 축하 우선
  if (score >= 100) { /* 직전 라운딩 기준 특화 멘트 */ }
  // ... 이하 평균 비교
}
```

---

### 문제: 예산관리 총지출 7,416,450 / 잔액 -3,358,752 오표시

**증상**: 현재 통장 잔액 1,121,896원인데 예산관리 화면에 잔액 -3,358,752원 표시

**원인**: 총지출이 `event_budgets.events[].spent` 합계를 사용 → 계획 예산 초과 시 마이너스 발생. 총예산도 계획값(4,057,698)으로 실제 수입과 다름

**해결**: 실제 `incomes` / `expenses` DB 합계 + `current_balance` 기준으로 교체
```javascript
// routes/finance.js - /budget 라우터
budgetSummary = {
  totalIncome:  incomes DB 합계,   // 총 수입
  totalExpense: expenses DB 합계,  // 총 지출
  currentBalance: budget.current_balance  // 실제 통장 잔액
};
```

---

### 문제: 입금/출금 등록 후 예산관리 화면 잔액 미반영

**원인**: 입금/출금 API가 `incomes`/`expenses`만 갱신하고 `event_budgets.current_balance`는 수동 관리

**해결**: `syncBudgetBalance()` 함수 추가 후 6개 API(수입/지출 등록·수정·삭제) 모두에 자동 호출
```javascript
async function syncBudgetBalance() {
  const totalIncome  = db.getTable('incomes').reduce((s, i) => s + i.amount, 0);
  const totalExpense = db.getTable('expenses').reduce((s, e) => s + e.amount, 0);
  const newBalance   = totalIncome - totalExpense;
  for (const b of db.getTable('event_budgets')) {
    await db.update('event_budgets', b.id, { current_balance: newBalance });
  }
}
```

---

---

### 문제: 홈 조편성 배너 EJS에서 require('moment') 오류

**증상**: Vercel 배포 후 홈화면 500 에러 — `Cannot find module 'moment'`

**원인**: EJS 템플릿 내부에서 `require('moment')`를 직접 호출 → Vercel 서버리스 환경에서 모듈 로드 실패

**해결**: 날짜 포맷을 라우터(`routes/index.js`)에서 미리 계산하여 `play_date_short`, `play_date_long`으로 뷰에 전달
```javascript
// routes/index.js
teamScheduleInfo = {
  play_date_short: formatDateShort(teamSchedule.play_date),
  play_date_long:  formatDateLong(teamSchedule.play_date),
  ...
};
```

---

### 문제: 조편성 배너 날짜가 하루 빠지게 표시 (6/13 → 6/12)

**증상**: 로컬에서는 정상, Vercel 배포 후 날짜가 하루 빠짐

**원인**: `new Date('2026-06-13T00:00:00+09:00')`을 UTC 서버에서 파싱하면 `2026-06-12T15:00:00Z`가 되어 `getDate()`가 12 반환

**해결**: `'YYYY-MM-DD'` 문자열을 직접 파싱하여 `new Date(y, m-1, d)` 로컬 생성자 사용
```javascript
function formatDateShort(dateStr) {
  const [y, m, d] = dateStr.split('-').map(Number);
  const day = new Date(y, m - 1, d).getDay();
  return `${m}/${d} (${DAYS_KO[day]})`;
}
```

---

### 문제: 조편성 모달 '일정 상세 보기' 클릭 시 탭 효과 미표시

**증상**: 버튼을 눌러도 눌림 애니메이션 없이 바로 페이지 이동

**원인**: `<a href>` 태그는 클릭 즉시 페이지 이동 → CSS transition 효과가 보이기 전에 화면 전환

**해결**: `<a>` → `<button>`으로 교체 + `ontouchstart/ontouchend` 인라인 처리 + `setTimeout(120ms)` 후 이동
```javascript
function tmGoDetail() {
  if (_tmDetailUrl) {
    setTimeout(function() { location.href = _tmDetailUrl; }, 120);
  }
}
```

---

---

### 문제: 일정 상태 confirmed가 목록에서 '취소'로 표시 {#20-일정-상태-confirmed가-목록에서-취소로-표시}

**증상**: 관리자가 직접 등록한 조편성 확정 일정(status=confirmed)이 일정 목록·상세 화면에서 빨간 '취소' 배지로 표시

**원인**: `list.ejs`, `detail.ejs`의 상태 표시 분기에 `confirmed` 케이스가 없어 `else`(취소)로 fall-through

**해결**: `closed` 조건에 `confirmed` 추가
```ejs
<%  } else if (schedule.status === 'closed' || schedule.status === 'confirmed') { %>
<span class="badge bg-secondary">마감</span>
```

---

### 문제: MongoDB 직접 수정 후 Vercel 캐시 불일치 {#21-mongodb-직접-수정-후-vercel-캐시-불일치}

**증상**: Node.js 스크립트로 MongoDB를 직접 수정했을 때 Vercel 앱에서 이전 데이터가 계속 노출

**원인**: `models/database.js`의 `mongoCache`가 앱 시작 시(`cacheLoaded=true`) 한번만 로드됨. 동일 인스턴스 재사용 중에는 캐시 갱신 없이 메모리 데이터 반환

**해결 방법**:
1. `getTableAsync()`는 매 요청마다 MongoDB 직접 조회 → 목록 라우트가 이를 사용하면 자동 최신화
2. 앱 내부 `db.update()` / `db.refreshCache()` 경유 수정만 캐시 자동 갱신 보장
3. 외부 스크립트로 직접 수정 시: 앱 재배포 또는 `db.refreshCache()` 엔드포인트 호출 필요

**근본 대응**: 관리자 조편성 등록은 반드시 앱의 edit API(`POST /schedules/:id/edit`) 경유 또는 MongoDB 수정 후 더미 배포(git push)로 캐시 강제 초기화

### 문제: CSS를 수정해 배포했는데 폰에서 스타일이 적용되지 않음 (2026-12-11)

**증상**: 시간별 날씨 카드를 추가하고 배포했지만, 폰 화면에서 카드 스타일 없이 텍스트가 세로로 풀려 표시됨. 홈 공지 배너 스타일도 동일하게 미적용 가능.

**원인**: `views/partials/header.ejs`의 `/css/style.css?v=N` 버전 번호와 `public/sw.js`의 `CACHE_NAME`이 그대로여서, 서비스워커/브라우저가 이전 CSS를 계속 사용함.

**해결 방법**:
1. `style.css` 수정 시 `header.ejs`의 `?v=` 번호를 올림 (37 → 38)
2. `sw.js`의 `CACHE_NAME`도 올림 (n2golf-v43 → v44)

**재발 방지**: CSS/JS 정적 파일을 수정하면 커밋 전에 위 두 값을 함께 올린다.

---

*마지막 업데이트: 2026-12-11*
