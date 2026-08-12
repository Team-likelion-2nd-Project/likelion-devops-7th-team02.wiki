### 작업 내용

<html>
<body>
<!--StartFragment--><h1 data-section-id="b0k6v6" data-start="260" data-end="282" class="PDq2pG_selectionAnchorContainer">CI/CD Pipeline 설계 문서<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<p data-start="284" data-end="350"><strong data-start="284" data-end="294">프로젝트명:</strong> 2nd-Project)<br data-start="314" data-end="317">
<strong data-start="317" data-end="325">작성자:</strong> 최윤재<br data-start="335" data-end="338">
<strong data-start="338" data-end="345">버전:</strong> v1.0</p>
<hr data-start="352" data-end="355">
<h1 data-section-id="1xnakwh" data-start="357" data-end="364">1. 목적</h1>
<p data-start="366" data-end="485">본 프로젝트는 GitLab CI/CD를 활용하여 애플리케이션의 <strong data-start="401" data-end="477">빌드(Build), 테스트(Test), Docker 이미지 생성(Build Image), Kubernetes 배포(Deploy)</strong>를 자동화한다.</p>
<p data-start="487" data-end="514">자동화된 파이프라인을 통해 다음 목표를 달성한다.</p>
<ul data-start="516" data-end="594">
<li data-section-id="ev78yx" data-start="516" data-end="532">
반복적인 배포 작업 자동화
</li>
<li data-section-id="fxbhfk" data-start="533" data-end="543">
코드 품질 유지
</li>
<li data-section-id="vv349d" data-start="544" data-end="554">
배포 시간 단축
</li>
<li data-section-id="mguep9" data-start="555" data-end="570">
운영 환경의 안정성 확보
</li>
<li data-section-id="ox38sr" data-start="571" data-end="594">
배포 실패 시 빠른 원인 파악 및 복구
</li>
</ul>
<hr data-start="596" data-end="599">
<h1 data-section-id="1e5y7xd" data-start="601" data-end="618">2. Pipeline 구성도</h1>
<pre class="overflow-visible! px-0!" data-start="620" data-end="1477"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Developer

      │
Git Push / Merge Request

      │
GitLab Repository

      │
GitLab Runner

      │
──────────────────────────────────────
Stage 1 : Build
──────────────────────────────────────
Backend Build (Gradle)

Frontend Build (React)

      │
──────────────────────────────────────
Stage 2 : Test
──────────────────────────────────────
Backend Unit Test

      │
──────────────────────────────────────
Stage 3 : Docker
──────────────────────────────────────
Backend Image Build

Frontend Image Build

↓

GitLab Container Registry Push

      │
──────────────────────────────────────
Stage 4 : Deploy
──────────────────────────────────────
Kubernetes Deploy

↓

Rolling Update

      │
──────────────────────────────────────
Stage 5 : Verify
──────────────────────────────────────
Health Check

↓

Rollout Status

↓

Deployment Complete</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="1479" data-end="1482">
<h1 data-section-id="1wu8osd" data-start="1484" data-end="1503">3. Pipeline Stage</h1>
<h2 data-section-id="11svh4s" data-start="1505" data-end="1523">Stage 1 : Build</h2>
<p data-start="1525" data-end="1527">목적</p>
<ul data-start="1529" data-end="1554">
<li data-section-id="y1d8zr" data-start="1529" data-end="1554">
프로젝트가 정상적으로 빌드되는지 확인한다.
</li>
</ul>
<p data-start="1556" data-end="1563">Backend</p>
<pre class="overflow-visible! px-0!" data-start="1565" data-end="1598"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>./gradlew clean build</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<p data-start="1600" data-end="1608">Frontend</p>
<pre class="overflow-visible! px-0!" data-start="1610" data-end="1648"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ10">npm</span><span> install

</span><span class="ͼ10">npm</span><span> run build</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<p data-start="1650" data-end="1654">실패 시</p>
<ul data-start="1656" data-end="1669">
<li data-section-id="e56wsj" data-start="1656" data-end="1669">
Pipeline 종료
</li>
</ul>
<hr data-start="1671" data-end="1674">
<h2 data-section-id="1tbjy7z" data-start="1676" data-end="1693">Stage 2 : Test</h2>
<p data-start="1695" data-end="1697">목적</p>
<ul data-start="1699" data-end="1710">
<li data-section-id="121wq70" data-start="1699" data-end="1710">
기능 테스트 수행
</li>
</ul>
<p data-start="1712" data-end="1717">수행 내용</p>
<ul data-start="1719" data-end="1738">
<li data-section-id="1h8uan0" data-start="1719" data-end="1738">
Backend Unit Test
</li>
</ul>
<p data-start="1740" data-end="1748">향후 추가 예정</p>
<ul data-start="1750" data-end="1768">
<li data-section-id="1k2v81s" data-start="1750" data-end="1768">
Integration Test
</li>
</ul>
<p data-start="1770" data-end="1774">실패 시</p>
<ul data-start="1776" data-end="1798">
<li data-section-id="1cx6rp5" data-start="1776" data-end="1798">
Docker Build 진행하지 않음
</li>
</ul>
<hr data-start="1800" data-end="1803">
<h2 data-section-id="1xnepyi" data-start="1805" data-end="1830">Stage 3 : Docker Build</h2>
<p data-start="1832" data-end="1834">목적</p>
<p data-start="1836" data-end="1863">애플리케이션을 Docker Image로 생성한다.</p>
<p data-start="1865" data-end="1872">Backend</p>
<pre class="overflow-visible! px-0!" data-start="1874" data-end="1903"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>backend:CommitSHA</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1905" data-end="1913">Frontend</p>
<pre class="overflow-visible! px-0!" data-start="1915" data-end="1945"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>frontend:CommitSHA</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1947" data-end="1951">이미지는</p>
<p data-start="1953" data-end="1978">GitLab Container Registry</p>
<p data-start="1980" data-end="1987">에 저장한다.</p>
<h3 data-section-id="lvyrxa" data-start="1989" data-end="2002">이미지 태그 정책</h3>
<p data-start="2004" data-end="2016">latest 사용 금지</p>
<p data-start="2018" data-end="2022">사용 예</p>
<pre class="overflow-visible! px-0!" data-start="2024" data-end="2069"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>backend:2fd13ab

frontend:2fd13ab</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2071" data-end="2092">Commit SHA를 태그로 사용한다.</p>
<hr data-start="2094" data-end="2097">
<h2 data-section-id="1u2bn6s" data-start="2099" data-end="2118">Stage 4 : Deploy</h2>
<p data-start="2120" data-end="2122">대상</p>
<p data-start="2124" data-end="2142">Kubernetes Cluster</p>
<p data-start="2144" data-end="2149">배포 방식</p>
<p data-start="2151" data-end="2165">Rolling Update</p>
<p data-start="2167" data-end="2178">적용 Manifest</p>
<pre class="overflow-visible! px-0!" data-start="2180" data-end="2256"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>k8s/

deployment/

service/

ingress/

configmap/

secret/

hpa/</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2258" data-end="2280">main 브랜치만 운영 환경에 배포한다.</p>
<hr data-start="2282" data-end="2285">
<h2 data-section-id="1fvmu7t" data-start="2287" data-end="2306">Stage 5 : Verify</h2>
<p data-start="2308" data-end="2315">배포 완료 후</p>
<p data-start="2317" data-end="2326">다음을 확인한다.</p>
<h3 data-section-id="nrybdo" data-start="2328" data-end="2344">Health Check</h3>
<pre class="overflow-visible! px-0!" data-start="2346" data-end="2374"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/actuator/health</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2376" data-end="2381">정상 응답</p>
<pre class="overflow-visible! px-0!" data-start="2383" data-end="2414"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{
  "status":</span><span class="ͼz">"UP"</span><span>
}</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<h3 data-section-id="hgw920" data-start="2416" data-end="2430">Rollout 확인</h3>
<pre class="overflow-visible! px-0!" data-start="2432" data-end="2529"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>kubectl rollout status deployment/backend

kubectl rollout status deployment/frontend</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<p data-start="2531" data-end="2538">정상 완료 시</p>
<p data-start="2540" data-end="2551">Pipeline 종료</p>
<hr data-start="2553" data-end="2556">
<h1 data-section-id="1tdm0op" data-start="2558" data-end="2572">4. Branch 전략</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Branch | 역할
-- | --
main | 운영 환경
develop | 개발 통합
feature/* | 기능 개발

</div></div>
<p data-start="3325" data-end="3401">민감한 정보는 Git 저장소에 포함하지 않고 GitLab CI/CD Variables 또는 Kubernetes Secret으로 관리한다.</p>
<hr data-start="3403" data-end="3406">
<h1 data-section-id="d7lcp7" data-start="3408" data-end="3418">7. 장애 대응</h1>
<h2 data-section-id="1p063y7" data-start="3420" data-end="3431">Build 실패</h2>
<p data-start="3433" data-end="3435">원인</p>
<ul data-start="3437" data-end="3452">
<li data-section-id="i5rfgh" data-start="3437" data-end="3452">
Compile Error
</li>
</ul>
<p data-start="3454" data-end="3456">조치</p>
<ul data-start="3458" data-end="3465">
<li data-section-id="v3boul" data-start="3458" data-end="3465">
코드 수정
</li>
</ul>
<hr data-start="3467" data-end="3470">
<h2 data-section-id="23vi67" data-start="3472" data-end="3482">Test 실패</h2>
<p data-start="3484" data-end="3486">원인</p>
<ul data-start="3488" data-end="3502">
<li data-section-id="zirefo" data-start="3488" data-end="3502">
Unit Test 실패
</li>
</ul>
<p data-start="3504" data-end="3506">조치</p>
<ul data-start="3508" data-end="3516">
<li data-section-id="1raiwk5" data-start="3508" data-end="3516">
테스트 수정
</li>
</ul>
<hr data-start="3518" data-end="3521">
<h2 data-section-id="1hnnlu3" data-start="3523" data-end="3541">Docker Build 실패</h2>
<p data-start="3543" data-end="3545">원인</p>
<ul data-start="3547" data-end="3562">
<li data-section-id="inkkee" data-start="3547" data-end="3562">
Dockerfile 오류
</li>
</ul>
<p data-start="3564" data-end="3566">조치</p>
<ul data-start="3568" data-end="3583">
<li data-section-id="inisaf" data-start="3568" data-end="3583">
Dockerfile 수정
</li>
</ul>
<hr data-start="3585" data-end="3588">
<h2 data-section-id="1utf54y" data-start="3590" data-end="3602">Deploy 실패</h2>
<p data-start="3604" data-end="3606">원인</p>
<ul data-start="3608" data-end="3632">
<li data-section-id="7s7cnt" data-start="3608" data-end="3632">
Kubernetes Manifest 오류
</li>
</ul>
<p data-start="3634" data-end="3636">조치</p>
<pre class="overflow-visible! px-0!" data-start="3638" data-end="3670"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>kubectl describe pod</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="3672" data-end="3696"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>kubectl logs</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<p data-start="3698" data-end="3700">확인</p>
<hr data-start="3702" data-end="3705">
<h2 data-section-id="vbkgkz" data-start="3707" data-end="3725">Health Check 실패</h2>
<p data-start="3727" data-end="3729">조치</p>
<p data-start="3731" data-end="3747">이전 버전으로 Rollback</p>
<pre class="overflow-visible! px-0!" data-start="3749" data-end="3800"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>kubectl rollout undo deployment/backend</span></code></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<hr data-start="3802" data-end="3805">
<h1 data-section-id="1sv4pr8" data-start="3807" data-end="3820">8. 향후 개선 계획</h1>
<p data-start="3822" data-end="3846">현재는 MVP 수준의 CI/CD를 구현한다.</p>
<p data-start="3848" data-end="3875">프로젝트가 발전하면 다음 기능을 추가할 예정이다.</p>
<ul data-start="3877" data-end="4061">
<li data-section-id="17owlct" data-start="3877" data-end="3914">
SonarQube 기반 코드 품질 검사(Quality Gate)
</li>
<li data-section-id="1x7to9p" data-start="3915" data-end="3956">
Trivy 기반 컨테이너 이미지 취약점 검사(Security Gate)
</li>
<li data-section-id="12huvqp" data-start="3957" data-end="3974">
Helm을 이용한 배포 관리
</li>
<li data-section-id="16ynzw2" data-start="3975" data-end="3999">
Slack 또는 Discord 배포 알림
</li>
<li data-section-id="2de6yf" data-start="4000" data-end="4013">
자동 Rollback
</li>
<li data-section-id="101expi" data-start="4014" data-end="4039">
Terraform Pipeline(IaC)
</li>
<li data-section-id="1vamcie" data-start="4040" data-end="4061">
ArgoCD 기반 GitOps 배포
</li>
</ul>
<hr data-start="4063" data-end="4066">
<h1 data-section-id="7clrzp" data-start="4068" data-end="4078">9. 기대 효과</h1>
<ul data-start="4080" data-end="4179">
<li data-section-id="1i635c8" data-start="4080" data-end="4109">
Git Push만으로 빌드부터 배포까지 자동 수행
</li>
<li data-section-id="dan2lp" data-start="4110" data-end="4122">
배포 과정의 표준화
</li>
<li data-section-id="pb39wk" data-start="4135" data-end="4145">
빠른 장애 대응
</li>
<li data-section-id="1vv7g2t" data-start="4146" data-end="4159">
안정적인 서비스 운영
</li>
<li data-section-id="137q9q4" data-start="4160" data-end="4179">
팀원 간 동일한 배포 환경 유지</li></ul><!--EndFragment-->
</body>
</html>

### 대상 문서

README.md

### 세부 작업

- [ ]
- [ ]
