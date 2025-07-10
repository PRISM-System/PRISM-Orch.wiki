<h1 class="text-2xl font-bold mt-1 text-text-100" level="1">자율 제조 구현을 위한 현장 작업자 친화적 혁신 AI 에이전트 개발 프로젝트 회의록</h1>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">📋 회의 정보</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>일시</strong>: 2025년 7월 10일</li>
<li class="whitespace-normal break-words" index="1"><strong>회의명</strong>: 요구사항 명세서(SRS) 작성 현황 점검 회의</li>
<li class="whitespace-normal break-words" index="2"><strong>과제번호</strong>: RS-2025-02214591</li>
<li class="whitespace-normal break-words" index="3"><strong>주관기관</strong>: 서울대학교 산학협력단</li>
<li class="whitespace-normal break-words" index="4"><strong>연구책임자</strong>: 강필성 교수</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">👥 참석자</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">대학 연구기관</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>서울대학교</strong>: 강형원, 김재희, 이우준 (AI 에이전트 오케스트레이션 모듈)</li>
<li class="whitespace-normal break-words" index="1"><strong>한양대학교</strong>: 손민주, 이윤서, 장종학 (모니터링 AI 에이전트 모듈)</li>
<li class="whitespace-normal break-words" index="2"><strong>성균관대학교</strong>: 박진주 (예측 AI 에이전트 모듈)</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">산업체 연구기관</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>㈜비아이매트릭스</strong>: 이수현, 한수연 (AI 에이전트 개발 도구 플랫폼)</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">📝 회의 안건 및 논의사항</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">1. 각 모듈별 SRS 작성 현황 보고</h3>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">1.1 AI 에이전트 오케스트레이션 모듈 (서울대학교)</h4>
<p class="whitespace-normal break-words"><strong>담당자</strong>: 강형원, 김재희, 이우준<br>
<strong>진행사항</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">SRS v1.0 완료 (IEEE 830 표준 기반)</li>
<li class="whitespace-normal break-words" index="1">사용자 자연어 질의 기반 Task 추출 기능 명세 완료</li>
<li class="whitespace-normal break-words" index="2">다중 AI 에이전트 조율 및 흐름 생성 로직 정의</li>
<li class="whitespace-normal break-words" index="3">지식 기반 검색(RAG) 및 제약조건 반영 메커니즘 설계</li>
</ul>
<p class="whitespace-normal break-words"><strong>주요 정의된 기능</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">F-01: 자연어 질의 기반 Task 추출</li>
<li class="whitespace-normal break-words" index="1">F-02: 에이전트 할당 및 흐름 생성</li>
<li class="whitespace-normal break-words" index="2">F-03: 지식 기반 검색</li>
<li class="whitespace-normal break-words" index="3">F-04: 실행 가능성 판단</li>
<li class="whitespace-normal break-words" index="4">F-05: 대화형 피드백 제공</li>
<li class="whitespace-normal break-words" index="5">F-06: 메모리 기반 맥락 유지</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">1.2 모니터링 AI 에이전트 모듈 (한양대학교)</h4>
<p class="whitespace-normal break-words"><strong>담당자</strong>: 손민주, 이윤서, 장종학<br>
<strong>진행사항</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">SRS v1.0 완료, 실시간 상태 모니터링 및 이상 탐지 기능 중심으로 설계</li>
<li class="whitespace-normal break-words" index="1">5가지 핵심 기능 모듈 정의 완료</li>
</ul>
<p class="whitespace-normal break-words"><strong>주요 정의된 기능</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">F-01: 실시간 모니터링 대시보드</li>
<li class="whitespace-normal break-words" index="1">F-02: 이벤트 탐지 (예: 08:00:00~08:16:00 구간 이상 탐지)</li>
<li class="whitespace-normal break-words" index="2">F-03: 이벤트 설명 (자연어 기반 원인 분석)</li>
<li class="whitespace-normal break-words" index="3">F-04: 예측 분석 과업 후보군 생성</li>
<li class="whitespace-normal break-words" index="4">F-05: 이벤트 위험 평가</li>
<li class="whitespace-normal break-words" index="5">F-06: 알림 및 경고 시스템</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">1.3 예측 AI 에이전트 모듈 (성균관대학교)</h4>
<p class="whitespace-normal break-words"><strong>담당자</strong>: 박진주<br>
<strong>진행사항</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">SRS v1.0 완료 (3차 수정본까지 진행)</li>
<li class="whitespace-normal break-words" index="1">멀티모달 데이터(구조화/비구조화/멀티모달) 통합 예측 시스템 설계</li>
<li class="whitespace-normal break-words" index="2">목적 지향적 해석 정보 생성 및 리스크 평가 메커니즘 포함</li>
</ul>
<p class="whitespace-normal break-words"><strong>주요 정의된 기능</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">데이터 모달리티 기반 모델 후보군 구성</li>
<li class="whitespace-normal break-words" index="1">모델 선택 및 성능 기반 최적화 추론</li>
<li class="whitespace-normal break-words" index="2">목적 지향적 해석 정보 생성</li>
<li class="whitespace-normal break-words" index="3">리스크 평가 및 제어 과업 후보군 도출</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">1.4 AI 에이전트 개발 도구 플랫폼 (㈜비아이매트릭스)</h4>
<p class="whitespace-normal break-words"><strong>담당자</strong>: 이수현, 한수연<br>
<strong>진행사항</strong>:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">SRS v2.0 완료, 제조업 개발자용 통합 개발 플랫폼 요구사항 정의</li>
<li class="whitespace-normal break-words" index="1">8가지 핵심 기능 영역별 사용자 요구사항 명세 완료</li>
</ul>
<p class="whitespace-normal break-words"><strong>주요 정의된 기능</strong>:</p>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">모델 선택 및 관리 (LLM 성능/비용/속도 기준 비교)</li>
<li class="whitespace-normal break-words" index="1">에이전트 설정 및 템플릿 관리</li>
<li class="whitespace-normal break-words" index="2">도구 선택 및 활용 (통계량 제공, 사용자 정의 도구 생성)</li>
<li class="whitespace-normal break-words" index="3">회사별 규정 등록 및 적용</li>
<li class="whitespace-normal break-words" index="4">자연어 대화 인터페이스</li>
<li class="whitespace-normal break-words" index="5">실시간 에이전트 모니터링</li>
<li class="whitespace-normal break-words" index="6">로그 및 이력 관리</li>
<li class="whitespace-normal break-words" index="7">결과 해석 및 설명 제공</li>
</ol>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">2. 공통 이슈 및 논의사항</h3>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">2.1 모듈 간 인터페이스 표준화</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>논의</strong>: 각 모듈 간 데이터 교환 방식 및 API 인터페이스 표준 필요</li>
<li class="whitespace-normal break-words" index="1"><strong>결정사항</strong>: 다음 회의에서 공통 인터페이스 스펙 정의 예정</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">2.2 사용자 요구사항 우선순위화</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>논의</strong>: 현장 작업자 친화적 기능과 전문가용 기능 간 우선순위 설정 필요</li>
<li class="whitespace-normal break-words" index="1"><strong>결정사항</strong>: 사용자 페르소나별 기능 매핑 작업 진행 예정</li>
</ul>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">2.3 비기능 요구사항 정의 미완료</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>현황</strong>: 모든 모듈에서 성능, 보안, 가용성 등 비기능 요구사항 정의 필요</li>
<li class="whitespace-normal break-words" index="1"><strong>액션아이템</strong>: 각 팀별로 다음 주까지 비기능 요구사항 추가 작성</li>
</ul>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">📋 액션 아이템</h2>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
담당자/팀 | 작업 내용 | 마감일 | 상태
-- | -- | -- | --
서울대학교 팀 | 오케스트레이션 모듈 비기능 요구사항 추가 | 2025.07.17 | 진행중
한양대학교 팀 | 모니터링 모듈 비기능 요구사항 추가 | 2025.07.17 | 진행중
성균관대학교 팀 | 예측 모듈 비기능 요구사항 추가 | 2025.07.17 | 진행중
비아이매트릭스 팀 | 플랫폼 비기능 요구사항 추가 | 2025.07.17 | 진행중
전체 팀 | 모듈 간 인터페이스 스펙 초안 작성 | 2025.07.17 | 대기

</pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">🎯 다음 회의 안건</h2>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">각 모듈별 비기능 요구사항 검토</li>
<li class="whitespace-normal break-words" index="1">모듈 간 인터페이스 표준화 방안 논의</li>
<li class="whitespace-normal break-words" index="2">통합 테스트 시나리오 설계 방향 논의</li>
<li class="whitespace-normal break-words" index="3">프로토타입 개발 일정 수립</li>
</ol>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">📅 다음 회의 일정</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>일시</strong>: 2025년 7월 17일 (목) 오후 2시</li>
<li class="whitespace-normal break-words" index="1"><strong>장소</strong>: 온라인 (Zoom)</li>
<li class="whitespace-normal break-words" index="2"><strong>회의 주제</strong>: SRS 최종 검토 및 설계 문서 작성 방향 논의</li>
</ul>
<hr>
<p class="whitespace-normal break-words"><strong>회의록 작성자</strong>: 프로젝트 관리팀<br>
<strong>작성일</strong>: 2025년 7월 10일<br>
<strong>배포</strong>: 전체 참여진</p>