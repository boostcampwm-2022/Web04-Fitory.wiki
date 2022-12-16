> 작성자 : 왕승재

<h1>유저 검색 개선</h1>
<h2>기존 방식</h2>
<ul>
<li>
<p>검색 페이지에 들어올 때 마다 모든 유저의 [ id, name, introduce, profile_image ]를 가져와 클라이언트로 전송한다.</p>
<pre><code class="language-tsx">const userProfileList = await this.userRepository
      .createQueryBuilder(&quot;user&quot;)
      .select(&quot;user.user_id&quot;, &quot;user_id&quot;)
      .addSelect(&quot;user.name&quot;, &quot;name&quot;)
      .addSelect(&quot;user.introduce&quot;, &quot;introduce&quot;)
      .addSelect(&quot;user.profile_image&quot;, &quot;profile_image&quot;)
      .getRawMany();
</code></pre>
</li>
<li>
<p>클라이언트측에서는 검색을 할 때 해당 검색어를 리스트의 name에서 찾아 일치하는 유저들을 보여준다.</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8cb2fcff-0ae2-45ab-895e-4bc2c210643e/IMG_8706.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074319Z&X-Amz-Expires=86400&X-Amz-Signature=eae97d22d0c1fb2b7ce6e11fec60b760b4de7aa8681095bdbf13503598c30be2&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22IMG_8706.PNG.png%22&x-id=GetObject" alt="IMG_8706.PNG" width="20%"></p>
</li>
</ul>
<h2>문제점</h2>
<ul>
<li>
<p>검색 페이지에 들어올 때 모든 유저의 정보를 가져오는게 너무 오래 걸린다.</p>
<ul>
<li>심지어 이걸 매번 검색 페이지에 들어올 때 마다 받아온다.</li>
</ul>
</li>
<li>
<p>검색 페이지에 들어오면 로딩 시간이 필요한 상황이라 사용자 입장에서 사용했을 때 심각한 불편을 느꼈다.</p>
</li>
<li>
<p>개발자 도구에서 네트워크를 확인해보니 모든 유저 정보를 가져오는데 대략 120ms이 걸리는 것을 볼 수 있으며, 다른 API와 비교했을 때 대략 4~6배 느린것을 확인할 수 있다.</p>
<ul>
<li>현재 대략 5000명 가짜 유저를 mock 데이터 생성기를 통해 DB에 삽입 된 상태이다.</li>
<li>즉, 5000명의 [ id, name, introduce, profile_image ]를 갖고오는데 120ms이 걸린다.</li>
<li>만약 서비스 이용자가 1만 명, 10만 명일 경우 매우 느릴 것으로 보인다.</li>
</ul>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e9cdb7fe-46ed-494c-b5b5-d9af9e968345/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.58.04.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074411Z&X-Amz-Expires=86400&X-Amz-Signature=6b6e5bf44af1353b722f61d64fdc78f3ce011fdb783ec2106ac6fa89d96a8db9&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.58.04.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.58.04.png"></p>
</li>
</ul>
<h2>고민</h2>
<ul>
<li>먼저 사용자 입장에서 검색 기능의 이용 빈도를 생각 했을 때 과연 얼마나 사용할까를 생각해봤다.</li>
<li>인스타를 생각해봤을 때 다른 사람을 팔로잉할 때 주로 검색 기능을 사용한다.</li>
<li>그 때문에 다른 기능에 비해 상대적으로 낮은 이용 빈도가 예상된다.
<ul>
<li>또한 검색 페이지에 들어온다고 해서 무조건 검색을 하는 것도 아니다.</li>
</ul>
</li>
<li>그래서 굳이 모든 유저 정보를 가져올 필요 없이 사용자가 검색어(이름)를 입력할 경우 해당 검색어에 해당되는 유저 정보들만 가져와서 보여주면 되지 않을까라는 생각을 했다.</li>
</ul>
<h2>개선 방법</h2>
<h3>검색 기능</h3>
<ul>
<li>수 천, 수 만 명의 유저들 중에서 사용자가 다른 유저의 정보를 찾고, 원하는 유저를 검색해 팔로잉을 하는 검색 기능은 우리 서비스(Fitory)에서 필수적인 기능이다.</li>
<li>제한된 프로젝트 개발 기간 동안 적절한 성능을 내는 검색 엔진을 개발하기 앞서 우리가 고려한 부분은 다음과 같다.
<ol>
<li>프로젝트 개발 기간이 제한적이다. → 러닝 커브가 있는 새로운 기술 스택을 사용하지 않고, 기존 기술 스택인 MySQL을 사용한다.</li>
<li>대용량 데이터에서 문자열 검색을 처리하는데 준수한 성능을 보여준다.</li>
</ol>
</li>
</ul>
<h3>LIKE</h3>
<ul>
<li>
<p>데이터베이스에서 문자열을 찾는 쿼리를 날릴 때 가장 먼저 떠오르는 것은 MySQL의 <code>LIKE</code>이다. 초기에는 <code>LIKE</code>를 이용한 쿼리를 개발하고, 추후에는 조회 시에 인덱스를 이용해서 성능을 개선할려 했다.</p>
<pre><code class="language-tsx">const userProfileList = await this.userRepository
      .createQueryBuilder(&quot;user&quot;)
      .select(&quot;user.user_id&quot;, &quot;user_id&quot;)
      .addSelect(&quot;user.name&quot;, &quot;name&quot;)
      .addSelect(&quot;user.introduce&quot;, &quot;introduce&quot;)
      .addSelect(&quot;user.profile_image&quot;, &quot;profile_image&quot;)
			.where(&quot;user.name like :name&quot;, { name: `%${userName}%`})
      .getRawMany();
</code></pre>
</li>
<li>
<p>그러나 알아본 결과 MySQL의 <code>LIKE</code>는 와일드카드(%)를 사용할 때 항상 인덱스를 이용하는 것이 아니다.</p>
<pre><code class="language-sql">SELECT ... FROM ... WHERE keyword LIKE 'A%';
</code></pre>
<ul>
<li>위와 같이 와일드카드가 키워드의 우측에만 있는 경우에는 인덱스를 이용할 수 있어서 <code>Index Range Scan</code>으로 검색한다.</li>
</ul>
<pre><code class="language-sql">SELECT ... FROM ... WHERE keyword LIKE '%A';
SELECT ... FROM ... WHERE keyword LIKE '%A%';
</code></pre>
<ul>
<li>반면에 위와 같이 와일드카드가 키워드의 좌측에 붙은 경우에는 어떤 문자로 시작하는지 알 수 없기 때문에 <code>Full Table Scan</code>으로 검색한다.</li>
</ul>
</li>
<li>
<p>즉, 제한적으로만 인덱스를 이용할 수 있게 되어서 좋은 선택지가 아니라고 생각했다.</p>
</li>
</ul>
<h3>FullText Search</h3>
<ul>
<li>MySQL에서는 문자열 검색을 위해 <code>LIKE</code> 외에 <code>FullText Search</code>를 제공한다.</li>
<li><code>FullText Search</code>는 단어나 구문에 대한 검색을 지원하고자 제공되는 방식이다.</li>
<li>검색하고자 하는 column에 <code>FullText Index</code>를 설정해주면, 문자열이 정해진 방법으로 분리되어 인덱스를 생성하고, 이를 빠르게 검색할 수 있다.</li>
<li>검색 키워드와 관련성이 높은 순으로 정렬할 수 있고, 추가적인 검색 규칙을 적용할 수 있다.</li>
<li>우리(Fitory)는 위와 같은 이유들로 <code>LIKE</code> 대신에 <code>FullText Search</code>를 이용해 검색 기능을 제공하기로 결정했다.</li>
</ul>
<h3>FullText Index</h3>
<ul>
<li>
<p><code>FullText Search</code>에서 인덱스를 생성하는 방법은 여러가지 있다.</p>
</li>
<li>
<p>인덱스는 파서가 문자열을 토크나이징한 후에 생성하게 된다. 이런 역할을 수행하는 파서가 여러가지 있지만 여기서는 두 가지만 다뤄본다.</p>
</li>
<li>
<p><strong>Built-In Parser</strong></p>
<ul>
<li><code>Built-In Parser</code>는 stopword(구분자)를 기준으로 키워드를 추출하는 방식이다. 공백이나 문장 기호 혹은 사용자가 지정한 특정 단어를 기준으로 토크나이징하게 된다.</li>
<li>예를 들어서, 구분자가 공백이라면 문장이 다음과 같이 쪼개집니다.</li>
</ul>
<pre><code>왕승재는 집에서 개발을 한다 -&gt; 왕승재는 / 집에서 / 개발을 / 한다

우리가 만든 운동기록서비스 -&gt; 우리가 / 만든 / 운동기록서비스
</code></pre>
<ul>
<li>위와 같은 방식으로 토크나이징 되어 있다면 “승재는” 혹은 “서비스” 와 같은 검색 키워드로는 위 문장을 검색할 수 없다.</li>
<li><code>FullText Search</code>는 토큰과 검색 키워드가 전부 일치하거나 전방(prefix) 일치한 경우에만 결과를 가져오기 때문이다.</li>
</ul>
</li>
<li>
<p><strong>N-gram Parser</strong></p>
<ul>
<li>
<p>위와 같은 문제를 해결해주는 파서도 존재한다. <code>N-gram Parser</code>는 MySQL에서 기본적으로 제공하기 때문에 <code>FullText Index</code>를 설정해줄 때 옵션으로 지정해주기만 하면 사용할 수 있다.</p>
<pre><code class="language-sql">ALTER TABLE articles ADD FULLTEXT INDEX ft_index (title,body) WITH PARSER ngram;

# OR

CREATE FULLTEXT INDEX ft_index ON articles (title,body) WITH PARSER ngram;
</code></pre>
</li>
<li>
<p>N-gram 파서는 지정된 토큰 사이즈를 기준으로 키워드를 추출합니다.</p>
</li>
<li>
<p>예를 들어서, 토큰 사이즈가 2 라면 문장이 다음과 같이 쪼개집니다.</p>
<pre><code>왕승재는 집에서 개발을 한다
-&gt; 왕승 / 승재 / 재는 / 는집 / 집에 / 에서 / 서개 / 개발 / 발을 / 을한 / 한다

우리가 만든 운동기록서비스
-&gt; 우리 / 리가 / 가만 / 만든 / 든운 / 운동 / 동기 / 기록 / 록서 / 서비 / 비스
</code></pre>
</li>
<li>
<p>위와 같은 방식으로 토크나이징 되어 있다면 “승재는” 는 “승재 / 재는” 로 검색되고, “서비스” 는 “서비 / 비스” 로 검색됩니다. 각각 두 개 씩 일치하기 때문에 <code>Built-In Parser</code>에서는 검색되지 않던 내용들이 검색되게 된다.</p>
</li>
</ul>
<blockquote>
<p>Space Handling : N-gram 파서는 공백이 포함된 경우 키워드로 추출하지 않는다.</p>
</blockquote>
</li>
</ul>
<h3>MATCH (…) AGAINST (…)</h3>
<ul>
<li><code>FullText Index</code>가 걸려있는 column에 한해서 <code>MATCH (…) AGAINST (…)</code>를 사용해서 검색을 이용할 수 있다.</li>
</ul>
<pre><code class="language-sql">SELECT ... FROM ... 
WHERE MATCH(column) AGAINST('keyword' IN NATURAL LANGUAGE MODE);

SELECT ... FROM ... 
WHERE MATCH(column) AGAINST('keyword' IN BOOLEAN MODE);
</code></pre>
<h3>Search Type</h3>
<ul>
<li>
<p><code>FullText Search</code>에서는 세 가지 종류의 검색 방식(search type)을 지원한다. 여기서는 위의 두 가지의 검색 방식을 알아본다.</p>
</li>
<li>
<p><strong>IN NATURAL LANGUAGE MODE</strong></p>
<ul>
<li>해당 모드는 검색 키워드를 토큰 사이즈로 분리한 후, 분리된 단어 중에서 하나라도 포함되는 데이터를 찾는다.</li>
<li>해당 모드는 검색 방식을 생략해서 적었을 때 기본 모드이고, 위와 같이 명시적으로 나타낼 수 있다.</li>
</ul>
</li>
<li>
<p><strong>IN BOOLEAN MODE</strong></p>
<ul>
<li>해당 모드는 검색 키워드를 토큰 사이즈로 분리한 후, 추가적인 검색 규칙을 적용해서 단어가 포함되는 데이터를 찾는다.</li>
</ul>
<pre><code class="language-sql">SELECT ... FROM ... 
WHERE MATCH(column) AGAINST('+A -B' IN BOOLEAN MODE);
</code></pre>
<ul>
<li>
<p>위와 같은 검색 규칙은 “A”는 포함하지만 “B”는 포함하지 않는 데이터를 검색한다.</p>
</li>
<li>
<p>이외에도 여러 가지 검색 규칙이 있다. 원하는 결과를 얻기 위해서 적절하게 조합하면 된다.</p>




| Operator | Description|
| -- | --|
|+ | 반드시 포함하는 단어|
|– | 반드시 제외하는 단어|
|> | 포함하면서 검색 순위를 높일 단어|
|< | 포함하지만 검색 순위를 낮출 단어|
|() | 하위 표현식으로 그룹화|
|~ | '-' 연산자와 비슷하지만 제외 시키지는 않고 검색 조건을 낮춤|
|* | 와일드카드|
|“” | 구문 정의|





</li>
</ul>
</li>
</ul>
<h3>Relevance</h3>
<ul>
<li>
<p><code>MATCH (…) AGAINST (…)</code>은 검색 키워드가 얼마나 많이 포함되어 있는 지에 따라서 관련성(relevance)이 결정된다. 관련성을 정렬해서 사용자에게 더욱 적절한 검색 결과를 보여줄 수도 있다.</p>
</li>
<li>
<p><code>WHERE</code>에 <code>MATCH (…)</code> 를 사용하면 반환된 row는 다음 조건이 충족하는 한 가장 관련성이 높은 항목부터 자동으로 정렬된다.</p>
<ul>
<li>명시적인 <code>ORDER BY</code>가 없어야한다.</li>
<li><code>Table Scan</code>이 아닌 <code>FullText Index Scan</code>을 사용해 검색을 수행해야 한다.</li>
<li>쿼리가 테이블을 조인하는 경우 <code>FullText Index Scan</code> 은 조인에서 가장 왼쪽에 있는 non-constant table 이어야 한다.</li>
</ul>
</li>
<li>
<p>keyword에 매칭되는 결과들의 count하는 쿼리 예시.</p>
<pre><code class="language-sql">SELECT COUNT(*) FROM articles
WHERE MATCH (title,body) AGAINST ('database' IN NATURAL LANGUAGE MODE);

+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.00 sec)
</code></pre>
<pre><code class="language-sql">SELECT
COUNT(IF(MATCH (title,body) AGAINST ('database' IN NATURAL LANGUAGE MODE), 1, NULL))
AS count
FROM articles;

+-------+
| count |
+-------+
|     2 |
+-------+
1 row in set (0.03 sec)
</code></pre>
</li>
<li>
<p>관련성 쿼리 예시</p>
<pre><code class="language-sql">SELECT id, MATCH (title,body)
AGAINST ('Tutorial' IN NATURAL LANGUAGE MODE) AS score
FROM articles;

// WHERE 또는 ORDER BY가 없기 때문에 정렬되지 않는다.
+----+---------------------+
| id | score               |
+----+---------------------+
|  1 | 0.22764469683170319 |
|  2 |                   0 |
|  3 | 0.22764469683170319 |
|  4 |                   0 |
|  5 |                   0 |
|  6 |                   0 |
+----+---------------------+
6 rows in set (0.00 sec)
</code></pre>
<pre><code class="language-sql">SELECT id, body, MATCH (title,body)
AGAINST ('Security implications of running MySQL as root'
IN NATURAL LANGUAGE MODE) AS score
FROM articles
WHERE MATCH (title,body) 
AGAINST('Security implications of running MySQL as root'
IN NATURAL LANGUAGE MODE);

+----+-------------------------------------+-----------------+
| id | body                                | score           |
+----+-------------------------------------+-----------------+
|  4 | 1. Never run mysqld as root. 2. ... | 1.5219271183014 |
|  6 | When configured properly, MySQL ... | 1.3114095926285 |
+----+-------------------------------------+-----------------+
2 rows in set (0.00 sec)
</code></pre>
</li>
</ul>
<p>출처 : <a href="https://dev.mysql.com/doc/refman/8.0/en/fulltext-natural-language.html"><a href="https://dev.mysql.com/doc/refman/8.0/en/fulltext-natural-language.html">https://dev.mysql.com/doc/refman/8.0/en/fulltext-natural-language.html</a></a></p>
<h2>적용기</h2>
<h3>검색 최소 글자 수, 토큰 사이즈 변경</h3>
<ul>
<li>
<p>단어의 길이가 지정된 길이보다 짧을 경우 무시된다.</p>
</li>
<li>
<p>MySQL5.7의 기본 길이는 아래와 같다.</p>
<pre><code class="language-sql">mysql&gt; show variables like '%ft_min%';
+--------------------------+-------+
| Variable_name            | Value |
+--------------------------+-------+
| ft_min_word_len          | 4     |
| innodb_ft_min_token_size | 3     |
+--------------------------+-------+
</code></pre>
</li>
<li>
<p>우리 서비스의 검색 기능은 이름을 검색하기 때문에 한 글자 단위로도 검색이 가능하게 검색 최소 글자 수를 1로 설정했고, 토큰 사이즈도 1로 설정했다.</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/65e63dcc-c99b-4126-8696-8249571e199f/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.20.25.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075518Z&X-Amz-Expires=86400&X-Amz-Signature=f8a54bc65de479d9ef0d521e39b4b1fac60ba33b85d89e2852e1da27c63a0cc0&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.20.25.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.20.25.png"></p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c1100550-4906-4ea1-b068-2903b8ed1cf2/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.20.35.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075505Z&X-Amz-Expires=86400&X-Amz-Signature=13af716dfdcc67a202b81cd89bb3ee47b7458a4032c5ff9469f2b00b3519391f&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.20.35.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.20.35.png"></p>
</li>
</ul>
<h3>FullText Index 적용</h3>
<ul>
<li>
<p>유저의 이름을 이용해 검색을 할 것이기 때문에 user 테이블의 name column을 <code>FullText Index</code>로 변경했다. Parser는 N-gram을 사용했다.</p>
<pre><code class="language-sql">ALTER USER user ADD FULLTEXT name_idx (name) WITH PARSER ngram;
</code></pre>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c95a52a5-70a6-448d-b51f-4bcceb5bf77b/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.22.06.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075455Z&X-Amz-Expires=86400&X-Amz-Signature=75eab3008629bc325bb26b622709778421004659f9278656ae47d9ee63e23452&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.22.06.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.22.06.png"></p>
<ul>
<li>적용 결과, user 테이블의 name column에 index_type이 FullText인 name_idx라는 새로운 Key가 생긴것을 확인할 수 있다.</li>
</ul>
</li>
</ul>
<h3>INNODB_FT_INDEX_TABLE</h3>
<ul>
<li>
<p><code>FullText Index</code> 적용 후, 이미 DB에 저장되어 있던 이름들은 <code>INNODB_FT_INDEX_TABLE</code>에 저장되며, 아래의 쿼리문을 통해 인덱싱된 단어들을 확인할 수 있다.</p>
<pre><code class="language-sql">select * from INFORMATION_SCHEMA.INNODB_FT_INDEX_TABLE;
</code></pre>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/31bf1b7d-ab4f-46be-88d2-ed41a7cd6861/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.17.40.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075446Z&X-Amz-Expires=86400&X-Amz-Signature=7049dcb8abcf94d764c17bfcf372b157d900bdf4d1dcc88e9fcca792b247db8f&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.17.40.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.17.40.png"></p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4893dba5-555a-4d0c-8388-a3f7bccd9a07/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.19.07.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075438Z&X-Amz-Expires=86400&X-Amz-Signature=59b16fc50c51b80bb8cd2bac64af548c35fabcfcc297d427062c30f625434bac&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.19.07.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.19.07.png"></p>
</li>
</ul>
<h3>INNODB_FT_INDEX_CACHE</h3>
<ul>
<li>
<p>만약 새로운 사용자가 가입하거나, 이름을 변경 했을 때, 즉, 새로 삽입된 데이터는 <code>INNODB_FT_INDEX_CACHE</code>에 저장되며, 아래의 쿼리문을 통해 캐싱된 단어들을 확인할 수 있다.</p>
<pre><code class="language-sql">select * from INFORMATION_SCHEMA.INNODB_FT_INDEX_CACHE;
</code></pre>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6417f630-a524-4bf7-88ee-33906051e7ee/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.18.55.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075426Z&X-Amz-Expires=86400&X-Amz-Signature=23e5fa438a28a8082ec7f01230e636c861c92ad17d83685694c6c4866e66e234&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.18.55.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.18.55.png"></p>
</li>
<li>
<p>아래 쿼리문 실행 시 서버가 종료 될 때 또는 캐시 크기가 <code>innodb_ft_cache_size</code>
와 <code>innodb_ft_total_cache_size</code>에서 정의 된 제한을 초과하는 경우에만 기본 검색 인덱스(<code>INNODB_FT_INDEX_TABLE</code>)와 결합된다.</p>
<pre><code class="language-sql">OPTIMIZE TABLE user;
</code></pre>
</li>
</ul>
<h3>쿼리 실행 결과</h3>
<pre><code class="language-sql">SELECT user_id, name, introduce, profile_image FROM `user` `User`
WHERE MATCH(name) AGAINST('+왕' IN BOOLEAN MODE);
</code></pre>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/bb247bc0-192a-4863-a631-314f70e9d33d/fts.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075407Z&X-Amz-Expires=86400&X-Amz-Signature=7b8ac32c760f7ae5f8c07923abdd241a005b94b2030a7bd4c374c365eeda36f3&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22fts.png%22&x-id=GetObject" alt="fts.png"></p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/38a2d145-aa20-4f66-82eb-db8b009bdf19/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.16.53.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075354Z&X-Amz-Expires=86400&X-Amz-Signature=6ed14a578431ef7ae510f1805aef17a12e7efe2b85aa5310dd63f75898b23453&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.16.53.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.16.53.png"></p>
<ul>
<li>검색이 잘 되는 것을 확인 할 수 있다.</li>
</ul>
<h3>결과 : <strong>GET API 성능</strong></h3>
<ul>
<li>
<p>120ms → 20ms</p>
<ul>
<li>약 83.3%의 성능 향상</li>
</ul>
</li>
<li>
<p>Before</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f8a1bda6-eb53-4507-8a30-fb967e8cd2ef/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_5.58.04.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075235Z&X-Amz-Expires=86400&X-Amz-Signature=127f6acbba9a7a38ecb4495e8d551eee16b7cf869dae18e96127faa8151307c3&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25205.58.04.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 5.58.04.png"></p>
</li>
<li>
<p>After</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3790ef7b-3f34-430f-b7d2-158024be2ab0/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-12-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_6.50.01.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075223Z&X-Amz-Expires=86400&X-Amz-Signature=e2a827c7f52b5a64e74714b11192d295d901fb500471b6ec4177b1984cd1a1fc&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-12-14%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25206.50.01.png%22&x-id=GetObject" alt="스크린샷 2022-12-14 오전 6.50.01.png"></p>
</li>
<li>
<p>이로 인해 사용자 경험 또한 대폭 향상된 것을 느낄 수 있었다.</p>
</li>
</ul>
<h3>결과 : k6 (VUs : 250)</h3>
<p><strong>개선 전</strong></p>
<ul>
<li><code>http_req_duration</code>
<ul>
<li>avg = 2.03s</li>
<li>p(90) = 3.98s</li>
<li>p(95) = 15.8s</li>
</ul>
</li>
</ul>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f9064ff6-052e-4ee0-8828-5f8c0b04baf0/%E1%84%89%E1%85%A5%E1%86%BC%E1%84%82%E1%85%B3%E1%86%BC_%E1%84%80%E1%85%A2%E1%84%89%E1%85%A5%E1%86%AB_%E1%84%8C%E1%85%A5%E1%86%AB.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075203Z&X-Amz-Expires=86400&X-Amz-Signature=345c5ef25147c9dba5ba98dbaee2ef22faa7b70a72b29a207db97cecd0e4e328&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25A5%25E1%2586%25BC%25E1%2584%2582%25E1%2585%25B3%25E1%2586%25BC%2520%25E1%2584%2580%25E1%2585%25A2%25E1%2584%2589%25E1%2585%25A5%25E1%2586%25AB%2520%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB.png%22&x-id=GetObject" alt="성능 개선 전.png" width="50%"></p>
<p><strong>개선 후</strong></p>
<ul>
<li><code>http_req_duration</code>
<ul>
<li>avg = 872.36ms</li>
<li>p(90) = 2.67s</li>
<li>p(95) = 4.79s</li>
</ul>
</li>
</ul>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a2cd3a74-3e86-4ba9-b069-1a1eb2e5b8fc/%E1%84%89%E1%85%A5%E1%86%BC%E1%84%82%E1%85%B3%E1%86%BC_%E1%84%80%E1%85%A2%E1%84%89%E1%85%A5%E1%86%AB_%E1%84%92%E1%85%AE.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075150Z&X-Amz-Expires=86400&X-Amz-Signature=02d7db6fae3c60ed772b75fc241a2c3212d0459ac9327ea184ec613dcf6ad9ab&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25A5%25E1%2586%25BC%25E1%2584%2582%25E1%2585%25B3%25E1%2586%25BC%2520%25E1%2584%2580%25E1%2585%25A2%25E1%2584%2589%25E1%2585%25A5%25E1%2586%25AB%2520%25E1%2584%2592%25E1%2585%25AE.png%22&x-id=GetObject" alt="성능 개선 후.png" width="50%"></p>
<p><code>**http_req_duration</code> 요약**</p>
<p><strong>avg</strong></p>
<ul>
<li>2.03s → 872.36ms
<ul>
<li>약 56.4%의 성능 향상</li>
</ul>
</li>
</ul>
<p><strong>p(90)</strong></p>
<ul>
<li>3.98s → 2.67s
<ul>
<li>약 32.9%의 성능 향상</li>
</ul>
</li>
</ul>
<p><strong>p(95)</strong></p>
<ul>
<li>15.8s → 4.79s
<ul>
<li>약 69.6%의 성능 향상</li>
</ul>
</li>
</ul>
<h1>통계 데이터 GET API 개선</h1>
<ul>
<li>검색 성능을 개선했지만 여전히 <code>http_req_duration</code>이 약 3초 정도 걸린다.</li>
<li>이를 해결하기 위해 API 성능을 다 조사해본 결과 통계 데이터를 가져오는 API가 상당히 오래 걸리는 것을 확인했다.</li>
</ul>
<h2>기존 방식</h2>
<pre><code class="language-tsx">const statistics = await this.statisticsRepository.find({
	  where: { gender, weight: betweenWeight },
	  order: { SBD_volume: &quot;ASC&quot; },
});

...
</code></pre>
<ul>
<li>
<p>사용자의 성별이 남성, 체중이 100kg 일 경우, 성별이 남자면서 체중이 93~105kg 인 모든 사용자의 3대 운동 총량을 가져옵니다. 그 후에, 3대 운동 총량을 기준으로 정렬합니다.</p>
</li>
<li>
<p>하지만 이럴 경우 체중이 93~105kg인 사용자들이 테이블에 여기저기 흩어져 있기 때문에 Full Table Scan을 통해 모든 사용자 정보를 가져옵니다.</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7c73ecf4-594b-43e3-a40b-11bbd8e33991/statistics_before.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T075101Z&X-Amz-Expires=86400&X-Amz-Signature=1c84d845fd781035cad5c46e2f1dcbb4a33ecba644c78eeb8122702e9195d4e5&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics_before.png%22&x-id=GetObject" alt="Query cost: 13815.59"></p>
<p>Query cost: 13815.59</p>
</li>
</ul>
<h2>개선 방법</h2>
<h3>아이디어</h3>
<ul>
<li>
<p>처음에는 체중을 정렬 시킨 상태로 <code>between</code>으로 가져오는 것이 휠씬 빠를 것이라 생각했다.</p>
<ul>
<li>between 93~105를 Index Range Scan으로 쭉 가져오는게 빠르고, 후에 정렬을 안해줘도 되기 때문이고 생각했다.</li>
</ul>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/14636e45-1d71-4944-b627-30394985208d/%E1%84%83%E1%85%A1%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%85%E1%85%A9%E1%84%83%E1%85%B3.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074954Z&X-Amz-Expires=86400&X-Amz-Signature=8997249bc4e00c74f068839a50b129568535dd7f494e6058c9fc9c8697121b35&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2583%25E1%2585%25A1%25E1%2584%258B%25E1%2585%25AE%25E1%2586%25AB%25E1%2584%2585%25E1%2585%25A9%25E1%2584%2583%25E1%2585%25B3.png%22&x-id=GetObject" alt="다운로드.png" width="50%"></p>
</li>
</ul>
<h3>체중 Index</h3>
<ul>
<li>
<p>하지만 실험 결과 성별로 인해 <code>Index Range Scan</code>을 과도하게 길게 한다는 것을 파악했다.</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/abf09397-45c5-480a-aecc-30603da7a178/statistics_weight.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074901Z&X-Amz-Expires=86400&X-Amz-Signature=ad74de5ea5a07139321dbcd14691bc20c4367040c0e821620ea2c110b2d84da8&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics_weight.png%22&x-id=GetObject" alt="Query cost: 10190.21"></p>
<p>Query cost: 10190.21</p>
<ul>
<li><code>Full Table Scan</code>보단 나아졌지만 여전히 느린 모습.</li>
</ul>
</li>
</ul>
<h3>성별 Index</h3>
<ul>
<li>
<p>오히려 성별로 정렬 시킨 상태로 가져오는 것이 휠씬 빠른 모습을 확인했다.</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/33cfc1e0-2c55-4543-8475-4cc4e34b4d64/statistics_gender.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074926Z&X-Amz-Expires=86400&X-Amz-Signature=2573d69c393ac63b274bdfcce56329fd015a6dc6bd5e02a87c848582464936c1&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics_gender.png%22&x-id=GetObject" alt="Query cost: 6951.00"></p>
<p>Query cost: 6951.00</p>
</li>
</ul>
<h3>Multi Column Index</h3>
<p>최종적으로 성별과 체중의 <code>Multi Column Index</code> 을 이용해 성능을 개선했다.</p>
<pre><code class="language-sql">ALTER TABLE SBD_statistics ADD INDEX gender_weight_idx (gender, weight);
</code></pre>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/dc6a8d44-a5ef-4a8c-8a8b-12f8ac71373e/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074849Z&X-Amz-Expires=86400&X-Amz-Signature=35924e203b9184099b2fc580bc45ca71e73054c89d17be9c520c80faed6567ca&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22Untitled.png%22&x-id=GetObject" alt="Untitled"></p>
<pre><code class="language-tsx">const statistics = await this.statisticsRepository.find({
	  where: { gender, weight: betweenWeight },
    // order: { SBD_volume: &quot;ASC&quot; },  index로 인해 정렬이 필요 없어진다.
});

...
</code></pre>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/59aae309-66d6-48ae-845a-5d6c880fc36e/%E1%84%83%E1%85%A1%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%85%E1%85%A9%E1%84%83%E1%85%B3_%281%29.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074837Z&X-Amz-Expires=86400&X-Amz-Signature=e4a54ffd722742fa73632fb42aa8e386ab6d0ee536aec7e9be91b7e5f1b4fdca&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2583%25E1%2585%25A1%25E1%2584%258B%25E1%2585%25AE%25E1%2586%25AB%25E1%2584%2585%25E1%2585%25A9%25E1%2584%2583%25E1%2585%25B3%2520%281%29.png%22&x-id=GetObject" alt="다운로드 (1).png" width="50%"></p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/609e2407-1e4a-4209-8ca0-ea8d93b16487/statistics_multi.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074822Z&X-Amz-Expires=86400&X-Amz-Signature=c6b8c0eaeb5365675ff279afd2560a297e1a5763388d0fd1880a9748b8144a92&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics_multi.png%22&x-id=GetObject" alt="Query cost: 3253.21"></p>
<p>Query cost: 3253.21</p>
<h2>결과</h2>
<h3>Query cost</h3>
<ul>
<li>13815.59 → 3253.21
<ul>
<li>약 76.4%의 성능 향상</li>
</ul>
</li>
</ul>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7c73ecf4-594b-43e3-a40b-11bbd8e33991/statistics_before.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074743Z&X-Amz-Expires=86400&X-Amz-Signature=a34af2c5cf4d65d27813a89baf33059d859a3dc4597cf99e6ea2af4e80fc1a5e&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics_before.png%22&x-id=GetObject" alt="Query cost: 13815.59"></p>
<p>Query cost: 13815.59</p>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/609e2407-1e4a-4209-8ca0-ea8d93b16487/statistics_multi.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074802Z&X-Amz-Expires=86400&X-Amz-Signature=6658598eed25f0283ca9a4c556af4bcdc648629a856a06a29b10236f4e760161&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics_multi.png%22&x-id=GetObject" alt="Query cost: 3253.21"></p>
<p>Query cost: 3253.21</p>
<h3>k6 (VUs : 150)</h3>
<p><strong>개선 전</strong></p>
<ul>
<li><code>http_req_duration</code>
<ul>
<li>avg = 541.85ms</li>
<li>p(90) = 1.87s</li>
<li>p(95) = 3.68s</li>
</ul>
</li>
</ul>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4e9e2a10-7d72-4a3c-98ac-ce4c13dc8e0c/statistics_%E1%84%80%E1%85%A2%E1%84%89%E1%85%A5%E1%86%AB_%E1%84%8C%E1%85%A5%E1%86%AB.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074649Z&X-Amz-Expires=86400&X-Amz-Signature=2f1bd7fe36cbc1d572fd6252521e7a709be544b09931cbc6f125dbef2bd82379&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics%2520%25E1%2584%2580%25E1%2585%25A2%25E1%2584%2589%25E1%2585%25A5%25E1%2586%25AB%2520%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB.png%22&x-id=GetObject" alt="statistics 개선 전.png" width="50%"></p>
<p><strong>개선 후</strong></p>
<ul>
<li><code>http_req_duration</code>
<ul>
<li>avg = 78.13ms</li>
<li>p(90) = 115.39ms</li>
<li>p(95) = 427.82ms</li>
</ul>
</li>
</ul>
<p><img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f4628073-9942-44b0-b4ad-3ee63c6e4ac2/statistics_%E1%84%80%E1%85%A2%E1%84%89%E1%85%A5%E1%86%AB_%E1%84%92%E1%85%AE.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221216T074637Z&X-Amz-Expires=86400&X-Amz-Signature=d94e0417434917a10cb389d990b26f184e23459a8f63b74b7333d5e8c9b2e3e5&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22statistics%2520%25E1%2584%2580%25E1%2585%25A2%25E1%2584%2589%25E1%2585%25A5%25E1%2586%25AB%2520%25E1%2584%2592%25E1%2585%25AE.png%22&x-id=GetObject" alt="statistics 개선 후.png" width="50%"></p>
<p><code>**http_req_duration</code> 요약**</p>
<p><strong>avg</strong></p>
<ul>
<li>541.85ms → 78.13ms
<ul>
<li>약 85%의 성능 향상</li>
</ul>
</li>
</ul>
<p><strong>p(90)</strong></p>
<ul>
<li>1.87s → 115.39ms
<ul>
<li>약 93.8%의 성능 향상</li>
</ul>
</li>
</ul>
<p><strong>p(95)</strong></p>
<ul>
<li>3.68s → 427.82ms
<ul>
<li>약 88.3%의 성능 향상</li>
</ul>
</li>
</ul>
