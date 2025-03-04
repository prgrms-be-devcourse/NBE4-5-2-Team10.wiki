<h1>커밋 컨벤션: Conventional Commits</h1>
<h3>커밋 유형별 이모지 매핑</h3>

커밋 유형 | 코드 | 사용 예시
-- | -- | --
✨feat | :sparkles: | 새로운 기능 추가
🐛fix | :bug: | 버그 수정
📚docs | :books: | 문서 업데이트 및 수정
♻️refactor | :recycle: | 코드 리팩토링
🚨test | :rotating_light: | 테스트 코드 추가 및 수정
🔧chore | :wrench: | 빌드/설정 변경 및 패키지 매니저 수정
💄rename | :lipstick: | 파일/폴더명 변경
🗑️remove | :wastebasket: | 파일/폴더 삭제


<pre><code class="language-bash"># 좋은 예
git commit -m &quot;✨ feat: 사용자 프로필 편집 기능 추가&quot;

# 나쁜 예
git commit -m &quot;🚀 기능 추가&quot;  # 유형 명시 누락!!! &lt; 꼭 적어서 무슨 내용인지 알아볼 수 있도록 해 주세요
</code></pre>
<p>참고 : 인텔리제이 깃 이모지 플러그인 설치하면 편하다</p>
<h3>2. 제목과 본문을 빈행으로 분리</h3>
<ul>
<li>커밋 유형 이후 제목과 본문은 한글로 작성하여 내용이 잘 전달될 수 있도록 할 것</li>
<li>본문에는 변경한 내용과 이유 설명 (어떻게보다는 무엇 &amp; 왜를 설명)</li>
</ul>
<h3><strong>3.여러가지 항목이 있다면 글머리 기호를 통해 가독성 높이기</strong></h3>
<p>&lt;aside&gt;
🛠</p>
<p>— 변경 내용1</p>
<p>— 변경 내용2</p>
<p>— 변경 내용3</p>
<p>&lt;/aside&gt;</p>
<h3>4. 한 커밋에는 한가지 문제만</h3>
<ul>
<li>추적 가능하게 유지하기</li>
<li>너무 많은 문제를 한 커밋에 담으면 추적하기 어려워요.</li>
</ul>
<!-- notionvc: fd5ed52c-3dc7-4255-abcc-7306c197aa9c -->