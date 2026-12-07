---
layout: default
title: WIRO 사용 시나리오
lang: ko
ref: usage
permalink: /usage/
---
{::nomarkdown}
{% include svg-defs.html lang=page.lang %}
<section class="hero" id="overview">
<p class="eyebrow">WRIST REMOTE OPERATION</p>
<h1>손목으로 넘기는<br>쇼츠와 웹툰</h1>
<p class="lead">WIRO(위로)는 갤럭시워치 같은 Wear OS 워치를 무선 터치패드처럼 써서, 페어링된 안드로이드 폰을 손대지 않고 넘기고 스크롤하게 해 주는 앱이에요. 폰을 거치대에 세워 두고 쇼츠(짧은 세로 영상)를 넘기거나 웹툰을 읽어 보세요.</p>
<ul class="pills">
<li>수집하는 개인정보 없음</li>
<li>로그인·광고 없음</li>
<li>워치 + 폰 두 앱</li>
</ul>
<figure>
{% include fig-hero.html lang=page.lang %}
</figure>
<p class="need"><strong>준비물</strong> Wear OS 워치(예: 갤럭시워치4 이상)와, 그 워치와 페어링된 안드로이드 폰. 폰과 워치 양쪽에 WIRO를 설치해야 해요.</p>
</section>

<section class="sec" id="start">
<h2>시작하기</h2>
<p class="sub">처음 한 번만 설정하면 돼요. 4단계면 끝나요.</p>
<div class="grid two">
<article class="card">
<div class="fig">
{% include fig-step1.html lang=page.lang %}
</div>
<h3><span class="step-no">1</span>폰과 워치에 WIRO 설치</h3>
<p>같은 앱(WIRO)을 폰과 워치 양쪽에 설치해요. 워치는 폰과 미리 페어링되어 있어야 해요.</p>
</article>
<article class="card">
<div class="fig">
{% include fig-step2.html lang=page.lang %}
</div>
<h3><span class="step-no">2</span>폰에서 WIRO 실행</h3>
<p>접근성 권한 안내 화면에서 <b>접근성 설정 열기</b>를 누르면, 먼저 이 서비스가 하는 일과 하지 않는 일이 나와요. 내용을 읽고 <b>동의하고 설정으로 이동</b>을 눌러요.</p>
<p class="note">‘동의 안 함’을 누르면 설정으로 넘어가지 않아요.</p>
</article>
<article class="card">
<div class="fig">
{% include fig-step3.html lang=page.lang %}
</div>
<h3><span class="step-no">3</span>접근성에서 WIRO 켜기</h3>
<p>접근성 설정의 ‘설치된 앱’(또는 ‘다운로드한 앱’) 목록에서 <b>WIRO</b>를 골라 스위치를 켜고, 안내 창에서 ‘허용’을 눌러요.</p>
<p class="note">스위치가 흐리게 막혀 있다면 <a href="#faq-permission">자주 묻는 질문</a>을 확인해 주세요.</p>
</article>
<article class="card">
<div class="fig">
{% include fig-step4.html lang=page.lang %}
</div>
<h3><span class="step-no">4</span>워치에서 WIRO 실행</h3>
<p>워치 앱 목록에서 WIRO를 열어요. 화면 위쪽 표시가 <b>연결됨</b>이면 준비 끝! 폰의 WIRO 앱에는 ‘워치 연결됨’이 표시돼요.</p>
</article>
</div>
</section>

<section class="sec" id="scenarios">
<h2>이럴 때 이렇게 써요</h2>
<p class="sub">워치에서 한 동작이 폰에서 어떻게 나타나는지 장면별로 보여 드려요.</p>
<div class="grid two">
<article class="card">
<h3>쇼츠 넘기기</h3>
<p class="situ">폰을 거치대에 세워 두고 쇼츠를 볼 때</p>
<div class="fig">
{% include fig-sc-shorts.html lang=page.lang %}
</div>
<div class="row"><span class="tag">워치</span><p>화면을 위로 가볍게 쓸어 올려요.</p></div>
<div class="row"><span class="tag phone">폰</span><p>다음 영상으로 넘어가요. 아래로 쓸어 내리면 이전 영상으로 돌아가요.</p></div>
</article>
<article class="card">
<h3>웹툰 연속 스크롤과 관성</h3>
<p class="situ">누워서, 식사하면서 웹툰을 볼 때</p>
<div class="fig">
{% include fig-sc-webtoon.html lang=page.lang %}
</div>
<div class="row"><span class="tag">워치</span><p>화면을 위아래로 드래그해요.</p></div>
<div class="row"><span class="tag phone">폰</span><p>드래그한 거리와 속도에 맞춰 폰 화면이 따라 스크롤돼요. 손을 떼면 앱 자체의 관성 스크롤이 이어져요.</p></div>
<p class="note">관성의 세기는 폰 앱 설정의 ‘관성(플링) 세기’에서 바꿀 수 있어요.</p>
</article>
<article class="card">
<h3>베젤로 미세 조정</h3>
<p class="situ">읽던 컷에서 조금만 더 내리고 싶을 때</p>
<div class="fig">
{% include fig-sc-bezel.html lang=page.lang %}
</div>
<div class="row"><span class="tag">워치</span><p>회전 베젤이나 크라운을 돌려요.</p></div>
<div class="row"><span class="tag phone">폰</span><p>화면이 조금씩 정확하게 움직여요.</p></div>
<p class="note">회전 베젤이나 크라운이 있는 워치에서 쓸 수 있어요.</p>
</article>
<article class="card">
<h3>페이지형 화면 넘기기</h3>
<p class="situ">한 페이지씩 가로로 넘기는 화면을 볼 때</p>
<div class="fig">
{% include fig-sc-page.html lang=page.lang %}
</div>
<div class="row"><span class="tag">워치</span><p>화면을 왼쪽·오른쪽으로 스와이프해요. 가운데 모드 글자를 길게 누르면 ‘페이지’ 모드가 되어, 위아래 스와이프로도 페이지가 넘어가요.</p></div>
<div class="row"><span class="tag phone">폰</span><p>화면을 가로로 스와이프한 것처럼 페이지가 넘어가요.</p></div>
<p class="note">폰 앱 설정에서 <b>이전 페이지 = 뒤로가기</b>를 켜면 ‘이전’이 폰의 뒤로가기로 실행돼요. 앱의 뷰어가 닫혀 버리면 이 설정을 꺼 주세요.</p>
</article>
<article class="card">
<h3>마우스 모드로 버튼 누르기</h3>
<p class="situ">좋아요, 다음 화처럼 스와이프로는 누를 수 없는 버튼을 눌러야 할 때</p>
<div class="fig">
{% include fig-sc-mouse.html lang=page.lang %}
</div>
<div class="row"><span class="tag">워치</span><p>화면 아래쪽 마우스 버튼을 탭해 마우스 모드를 켜요. 드래그하면 커서가 움직이고, 탭은 클릭, 길게 누르면 길게 누르기예요.</p></div>
<div class="row"><span class="tag phone">폰</span><p>폰 화면에 커서가 나타나 움직이고, 탭하면 그 자리를 눌러 줘요. 마우스 버튼을 다시 탭하면 꺼져요.</p></div>
<p class="note">커서가 움직이는 속도는 폰 앱 설정의 ‘포인터 속도’에서 바꿀 수 있어요.</p>
</article>
</div>
<p class="sub" style="margin-top:16px">방향이 반대로 느껴지면 폰 앱 설정에서 ‘스크롤 방향 반전’, ‘페이지 방향 반전’을 켜 보세요. 스크롤 감도도 같은 화면에서 조절해요.</p>
<ul class="chips">
<li>스크롤 감도</li>
<li>관성(플링) 세기</li>
<li>포인터 속도</li>
<li>스크롤 방향 반전</li>
<li>페이지 방향 반전</li>
<li>이전 페이지 = 뒤로가기</li>
</ul>
</section>

<section class="sec" id="watch-guide">
<h2>워치 화면 안내</h2>
<p class="sub">워치 화면 전체가 터치패드예요. 화면에는 몇 가지 표시만 있어요.</p>
<div class="diagram">
<div class="fig">
{% include fig-watch-ui.html lang=page.lang %}
</div>
<div>
<ol class="legend">
<li><strong>연결 상태 칩 (위쪽)</strong><span class="d">폰과의 연결 상태를 보여 줘요.</span>
<ul class="states">
<li class="st-search">검색 중</li>
<li class="st-ok">연결됨</li>
<li class="st-perm">폰 권한 필요</li>
<li class="st-off">연결 끊김</li>
</ul></li>
<li><strong>모드 글자 (가운데)</strong><span class="d">‘스크롤’ 또는 ‘페이지’. 길게 누르면 모드가 바뀌어요.</span></li>
<li><strong>마우스 버튼 (아래쪽)</strong><span class="d">탭하면 마우스 모드가 켜지고 꺼져요.</span></li>
<li><strong>왼쪽 가장자리 → 앱 닫기</strong><span class="d">화면 왼쪽 가장자리에서 시작해 오른쪽으로 끌면 앱이 닫혀요. 뒤로 버튼으로도 닫을 수 있어요. 그 밖의 위치에서 시작한 좌우 스와이프는 페이지 넘김이라 앱이 닫히지 않아요.</span></li>
<li><strong>화면 전체 = 터치패드</strong><span class="d">어디든 드래그하고, 스와이프하고, 탭해 보세요.</span></li>
</ol>
</div>
</div>
<div class="state-help">
<strong>칩이 ‘연결됨’이 아닐 때</strong>
<ul>
<li><b>검색 중</b> 폰을 찾고 있어요. 잠시 기다려 보세요.</li>
<li><b>폰 권한 필요</b> 폰에서 접근성 설정을 켜야 해요. <a href="#faq-permission">방법 보기</a></li>
<li><b>연결 끊김</b> 폰과 연결이 끊어졌어요. <a href="#faq-connect">방법 보기</a></li>
</ul>
</div>
</section>

<section class="sec faq" id="faq">
<h2>자주 묻는 질문</h2>
<details id="faq-connect">
<summary>연결이 안 돼요</summary>
<div class="ans">
<ul>
<li>워치와 폰이 페어링되어 있는지 확인해 주세요 (Galaxy Wearable 앱 등).</li>
<li>폰과 워치 양쪽에 WIRO가 설치되어 있어야 해요.</li>
<li>워치에서 WIRO를 열어 두세요. 폰의 WIRO 앱 상태가 ‘워치 연결 안 됨’이면 워치 앱을 열면 돼요.</li>
<li>워치 칩이 ‘연결됨’으로 바뀌는지 확인해 주세요.</li>
</ul>
</div>
</details>
<details id="faq-permission">
<summary>‘폰 권한 필요’가 떠요</summary>
<div class="ans">
<p>폰의 접근성 설정에서 WIRO가 꺼져 있다는 뜻이에요. 폰의 WIRO 앱을 열면 지금 상태가 보여요.</p>
<ul>
<li><b>접근성 꺼짐</b> 설정 → 접근성 → 설치된 앱 → WIRO를 켜 주세요.</li>
<li><b>접근성 켜짐 · 서비스 실행 안 됨</b> 접근성 스위치를 껐다가 다시 켜 보세요.</li>
<li>스위치가 흐리게 막혀 있나요? APK를 직접 설치한 경우 안드로이드 13 이상에서 ‘제한된 설정’ 때문에 막힐 수 있어요. 설정 → 애플리케이션 → WIRO에서 오른쪽 위 ⋮ 메뉴의 <b>제한된 설정 허용</b>을 누른 뒤 다시 켜 주세요.</li>
</ul>
</div>
</details>
<details id="faq-privacy">
<summary>내 화면 내용을 읽나요?</summary>
<div class="ans">
<p><b>아니요.</b> 접근성 서비스는 워치로 조작할 때 폰 화면에 스와이프·스크롤·탭 제스처를 입력하고, 뒤로가기를 실행하는 데에만 써요. 화면에 표시된 글, 이미지, 입력한 정보를 읽거나 저장하지 않고, 개인정보를 수집하거나 외부로 보내지 않아요. 워치와 폰 사이의 조작 신호는 사용자가 페어링한 두 기기 사이에서만 오가요.</p>
<p>접근성은 안내와 동의를 거친 뒤 사용자가 직접 켜고, 설정 → 접근성에서 언제든 끌 수 있어요. 자세한 내용은 <a href="{{ '/' | relative_url }}">개인정보처리방침</a>에서 확인할 수 있어요.</p>
</div>
</details>
<details id="faq-battery">
<summary>배터리는요?</summary>
<div class="ans">
<ul>
<li>워치 앱이 열려 있고 연결된 동안에는 워치 화면이 켜져 있어요. 입력 없이 2분이 지나면 꺼질 수 있어요.</li>
<li>쓰지 않을 때는 워치 앱을 닫아 주세요. 왼쪽 가장자리에서 오른쪽으로 끌거나 뒤로 버튼을 누르면 돼요.</li>
<li>폰의 배터리 최적화 때문에 접근성 서비스가 자주 꺼진다면, 설정 → 애플리케이션 → WIRO → 배터리에서 <b>제한 없음</b>으로 바꿔 보세요.</li>
</ul>
</div>
</details>
</section>

<p class="disclaimer">WIRO는 특정 동영상·웹툰 서비스와 제휴하거나 관련된 앱이 아니에요. 각 앱의 화면 구성에 따라 일부 동작이 다르게 작동할 수 있어요. 그림은 설명을 위해 새로 그린 예시 화면이에요.</p>
{:/nomarkdown}
