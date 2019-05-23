def hashtext(stringText):
""주어진 문자열을 해시하는 것으로부터 처음 16자리 숫자의 문자열을 반환합니다.""
return hashlib.md5(str(stringText).encode('utf-8')).hexdigest()[:16]     

#  16자리에 의미는 hashid 테이블을 보면 체크섬 값? 처럼 있음. 그게 16자리 임.
-> item_id()에서 한 번 사용됨.

#hashlib import한 것을 md5 했다는 의미는 크롤링 중 파일 경로의 중복을 방지하기 위함이다.
#유니코드를 바이트 열로 변환할 때는 인코드 encode 메소드를 사용한다.
#변환 후 암호화를 위해서 hexdigest()를 해준다.

결론 : hashid에 체크섬 값들의 문자열을 반환 할 때 파일 경로의 중복을 방지하고 바이트 열로 반환 후 암호화하기 위한 함수
---

def item_id(entityName, text, cursor):
""연관된 텍스트가 주어지면 엔티티의 고유 ID를 데이터베이스에서 검색하십시오.
행이 아직 없으면 삽입됩니다. 엔티티는 문장 또는 단어 일 수 있습니다.""

-Table 이름은 뒤에 s를 붙혀주고
Colum 이름은 s가 없음을 나타나기 위해 entity name 매개변수를 지정

-여기서 hashtext가 한 번 이용이 된다.
hashid = hashtext(text)로 함수를 사용 하는데 이 텍스트에 16자리의 해시가 존재하는지 확인하라
						# 위 함수에는 처음 16자리 숫자의 문자열 반환하라고 했으니까.
그걸 hashid (테이블임) 로 사용하겠다.!

SQL= 문에 조건을 뽑아내서 IF가 참이라면
cursor.execute(SQL, (hashid))를 실행시키고
row = cursor.fetchone() 해서 한 행을 뽑아내서 row에 집어 넣는다.

거짓이라면(item을 찾지 못한다면!) return hashid 한다.

결론 : 연관된 텍스트가 들어오면 데이터베이스에서 검색하고 행이 없다면 삽입 시키고 행이 있다면 그 행을 뽑아낸다
-----

def get_words(text) : 	#words니까 테이블이다.
""주어진 텍스트 문자열에 있는 단어를 검색하십시오. 반환 값은 첫 번째 멤버가 소문자인 튜플 목록이며,
두 번째 멤버는 텍스트에 있는 갯수입니다. ""
-> 이 말은 만약 어떤 문장이 있으면 그걸 딕셔너리 식으로 뽑아내면.. 그 문장 안에 그 문장이 몇 번 들어가는 지가 벨류, 키가 문장

# re. - re 모듈을 이용해 패턴 탐색하는 방법 (regular expression)
-> re.complie('[%s]') 뜻은 패턴 문자열 %s를 패턴 객체로 컴파일
-> re.escape(string.punctuation) 뜻은 영문자, 숫자가 아닌 문자(특수문자)에 대하여 백슬러시 문자를 추가함.

#sub () 메서드는 문자열을 첨자 텍스트로 표시하는 데 사용됨
-> <sub> 문자열 </ sub> 이런 느낌

# \w+ 뜻은 한 개 이상의 알파벳 또는 숫자

wordslist = wordsRegexp.findall(text.lower())	# 소문자 버전을 다 찾아서 wordslist에 삽입

return Counter(wordslist).items() 	# 리턴은 딕셔너리 식으로 키 벨류로 뽑아서 wordslist를 뽑은 후 counter한다.

#def train_me, def chat_flow에서 한 번 인용된다.

결론 : 아직 좀 더 공부해봐야 할 듯...?

------

def set_association(words, sentence_id, cursor):		# words = 딕셔너리 형태로 위에 get_words 함수에서 

"""튜플의 목록 인 "단어"를 전달하십시오. 각 튜플은 단어, 개수입니다.
( "a_word"및 발생 횟수 - 즉 ( "the", 3)은 문장에서 발생한 3 번을 의미 함)
이 함수는 아무 것도 반환하지 않습니다. 데이터베이스의 연관 테이블 만 업데이트합니다.

word_id에 대한 현재의 연관성이 0이면, 새로운 단어 - 문장 연관성이 추가된다
word_id에 대한 현재의 연관성이> 0이면, 단어 - 문장 연관성은 새로운 가중치로 갱신된다
이것은 기존의 연관 가중치 (get_association에 의해 전달 된)와 새로운 가중치"""

sum([n * len(word) for word, n in words])
# words 테이블에서 n만큼 word에 길이와 곱한 걸 다 합친 것을 words_length에 삽입

봇은 여기서 단어를 통해 반복하고 human의 문장과 연결시켜서 대조하는 듯

for word, n in words : 

word_id = item_id('word', word, cursor)    # 단어를 반복하면서 ID가 존재하지 않으면 human과 연관 시키며 새로운 단어 + 해시 ID가 문장에 삽입됨
weight = sqrt(n / float(words_length))	# 반복되는 단어는 더 높은 가중치를 얻고 긴 문장의 길이를 줄여주는 부분

association = get_association(word_id,sentence_id, cursor)	# 뒤에 나와 있는 get_association을 인용하는 부분

# def train_me에서 한 번 인용된다.
---

def get_association(word_id, sentencem_id, cursor) :

"
문장과 문장을 연결하는 가중치가 연결되지 않으면(가중치를 얻지 못하면) 0을 반환합니다. 이미 연관이 있는지 확인하기 위해 set_association 함수에서 호출됩니다.
get_association 함수는 뒤에 나올 get_matches() 함수에서 참조되어 입력 된 문장을 응답 문장과 일치시킨다."

만약 if row:
	weight = row["weight"] 를 해주고
else : 이면
	return 0 을 해준다.
# def chat_flow에서 한 번 인용된다.
-----
def get_matches(words, cursor):
"""데이터베이스에서 가장 가능성있는 문장 응답 검색 후 human word에 전달하고, 연관 테이블의 데이터를 기반으로 서로 다른 문장에 대한 가중치를 계산합니다"""

위에서 쓰엿던(set_assoc 함수에서 쓰였음) words_lenght를 한 번 더 사용 함.
 words_length = sum([n * len(word) for word, n in words])  

if (DEBUG_MATCH == True): print("DEBUG_MATCH: words list", words, " words_length:", words_length )	#여기에 들어감

weight = (n / float(words_length)) 또한 한번 더 사용 됨

    for i in range(0,listSize):
        row = cursor.fetchone()
        if row:
            results.append([row["sentence_id"], row["sentence"], row["sum_weight"]]

-> 예진이가 저번에 말해줬던 거 처럼 10만큼의 크기가 담긴 리스트에 위 3개의 데이터들을 추가 시킴! (results 테이블은 빈 리스트 공간이고 
							그 공간 안에는 connection_id, sentence_id, sentence, weight 속성이 있다.)

#그나저나 connection_id에 정체는 아직 모르겠다.

else :
break

return 값은 results 인데 함수 바로 밑에 보면 results는 빈 리스트로 시작해서 많은 if 문과 for문을 통해 위 3개 데이터들이 추가 된 것을 return함.
# def chat_flow에서 한 번 인용됨.
---

def feedback_stats(sentence_id, cursor, previous_sentence_id = None, sentiment = True) :
쉬운 함수라 바로 결론 : 이 함수는 문장 들을 이용해서 sentences 테이블에 있는 used 에 갯수를 +1 시켜준다. (used는 hi나 그런 문장들에 사용 횟수)

---
def train_me(inputSentence, responseSentence, cursor) :

inputWords = get_words(inputSentence) 
responseSentenceID = item_id('sentence', responseSentence, cursor) 
set_association(inputWords, responseSentenceID, cursor)		#set_association 함수를 인용해서 매개변수를 둠

결론 : 위 함수들을 인용하여 단어의 튜플 목록 + 발생 횟수을 하여 inputWords라는 변수에 넣어 두어 다른 변수에서 사용

---
def chat_flow(cursor, humanSentence, weight) :
	humanWords = get_words(humanSentence)  # human이 쓰는 말을 변수에 저장해둠
	matches = get_matches(humanWords, cursor) 

if len(maches) == 0 :		# 즉 아무 문장이 없다면
	botSentence = NO_DATA
	trainMe = True
    else:
        sentence_id, botSentence, weight = matches[0]	# 문장이 있다면 maches 0번 째 인덱스에 3개의 데이터를 삽입해라.

return botSentence, weight, trainMe

결론 : 사용자가 입력한 값과, 가중치를 chat_flow메소드에 넘기는데, 그 메소드의 return 되는 값 3개를 챗봇이 무엇을 대답해야 하는지(botSentence)와
, 가중치(weight), 도와달라할지말지(Trainme) 에 대한 정보를 각각 변수에 대입하여, 다음 그다음 반복에서 사용한다.
ex) Bot> Please can you train me - enter a response for me to learn (Enter to Skip)
사용자가 아무엽력을 하지않고 enter을 쳤다면
Bot> OK, moving on... 라 하고 train me=false로 잡는다.

그리고 입력 받은 값이 NO_DATA (맨 앞에 이용되는 상수) 즉  "Sorry I don't know what to say"를 반환한다.
-------------------

내가 생각하는 이 챗봇에 흐름도 :
1. 우선 데이터베이스에는 BOT에 sentence가 담겨져 있고 그에 따른 체크섬 값이 있다. 

2. 봇은 처음 시작만 무조건 hello! 를 무한 반복한다.

3. 그 후 human이 문장을 입력했다면 def item_id를 인용해 데이터베이스에서 검색하고 행이 없다면 삽입 시키고 행이 있다면 그 행을 뽑아내서 입력한다
3-1. 입력 하는 법은 hashid를 검색하여서 뽑아낸다. 그러면 그에 맞는 sentence를 입력해줌.

4. 만약 쓸데 없는 특수문자 그런게 나오면 \(백슬러시)를 붙인다. 그리고 그걸 컴파일 시켜서 따로 저장해둔다.

5. 만약 bot이 처음 보는 단어거나 자신에 데이터와 관련 없는 질문이라면 "Please can you train me"라고 답한다.
5-1 사용자가 입력을 train 해준다면 (입력해준다면) humansentence 변수(속성)에 넣어둔 후 데이터베이스에 저장한다.
5-2 "3 Thanks I've noted that"을 출력한다.
5-3 만약 아무 대답안하고 enter 치면 " OK, moving on..."를 입력한다.
5-4. 그 후 train_me == false로 저장해둔다.
6. botSentence, weight, trainMe = chat_flow(cursor, humanSentence, weight) 	# 여기서 trainme가 true, false일 수 도 있다.