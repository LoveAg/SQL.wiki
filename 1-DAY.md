* Oracle Database 11g Express Edition (무료)
* SQL Developer Download (무료 - Oracle 회원가입) (접속 관리 툴(토드, 오렌지, SQLGATE) 유료 툴)
  * connection 추가해서 hr 로 테스트 시 Network 오류날 경우 
    -  제어판 > 서비스 관리 > OracleServiceXE, OracleXEtNSListner 서비스 시작 후 다시 접속 

* 날짜 + 숫자 = 가능 ( 더 해진 숫자만큼 날짜의 달과 일이 변경됨)
* 실행 순서 : from > where > group By > having > select > order by (그래서 order by 에서 alias 사용 가능하나 groupBy, having에선 사용 못함)
* 집계함수는 NULL을 무시한다.


/*
[1 일차 수업]
1. 오라클 소프트웨어 다운로드(express edtion 11g)

2. 설치 (관리자권한 : SYSTEM, SYS) 암호 설정 > 1004

3. 오라클 접속 관리 툴(SqlDeveloper)
   (오라클 DB : IP(서버), PORT(1521) , SID(전역 데이터베이스 이름)(XE) -> Oracle(ORCL)

4. 접속 관린 툴(토드 , 오렌지 , SQLGATE) 유료 툴

5. Tool 에서 SYSTEM,1004 접속 
5.1 HR 계정에 대해서 unlock 사용가능
5.2 kosta,1004 계정 생성 > connect , resource 권한 부여 > 접속

6. 계정 생성 권한 부여 쿼리문
-- USER SQL
CREATE USER kosta IDENTIFIED BY 1004 
DEFAULT TABLESPACE "USERS"
TEMPORARY TABLESPACE "TEMP";

-- ROLES
GRANT "CONNECT" TO kosta WITH ADMIN OPTION;
GRANT "RESOURCE" TO kosta WITH ADMIN OPTION;
ALTER USER kosta DEFAULT ROLE "CONNECT","RESOURCE";

drop table emp;
drop table dept;


7. [실습 테이블 구성]

CREATE TABLE EMP
(EMPNO number not null,
ENAME VARCHAR2(10),
JOB VARCHAR2(9),
MGR number ,
HIREDATE date,
SAL number ,
COMM number ,
DEPTNO number );
--alter session set nls_date_format='YYYY-MM-DD HH24:MI:SS';

delete from emp;


INSERT INTO EMP VALUES
(7369,'SMITH','CLERK',7902,'1980-12-17',800,null,20);
INSERT INTO EMP VALUES
(7499,'ALLEN','SALESMAN',7698,'1981-02-20',1600,300,30);
INSERT INTO EMP VALUES
(7521,'WARD','SALESMAN',7698,'1981-02-22',1250,200,30);
INSERT INTO EMP VALUES
(7566,'JONES','MANAGER',7839,'1981-04-02',2975,30,20);
INSERT INTO EMP VALUES
(7654,'MARTIN','SALESMAN',7698,'1981-09-28',1250,300,30);
INSERT INTO EMP VALUES
(7698,'BLAKE','MANAGER',7839,'1981-04-01',2850,null,30);
INSERT INTO EMP VALUES
(7782,'CLARK','MANAGER',7839,'1981-06-01',2450,null,10);
INSERT INTO EMP VALUES
(7788,'SCOTT','ANALYST',7566,'1982-10-09',3000,null,20);
INSERT INTO EMP VALUES
(7839,'KING','PRESIDENT',null,'1981-11-17',5000,3500,10);
INSERT INTO EMP VALUES
(7844,'TURNER','SALESMAN',7698,'1981-09-08',1500,0,30);
INSERT INTO EMP VALUES
(7876,'ADAMS','CLERK',7788,'1983-01-12',1100,null,20);
INSERT INTO EMP VALUES
(7900,'JAMES','CLERK',7698,'1981-10-03',950,null,30);
INSERT INTO EMP VALUES
(7902,'FORD','ANALYST',7566,'1981-10-3',3000,null,20);
INSERT INTO EMP VALUES
(7934,'MILLER','CLERK',7782,'1982-01-23',1300,null,10);

COMMIT;

CREATE TABLE DEPT
(DEPTNO number,
DNAME VARCHAR2(14),
LOC VARCHAR2(13) );

INSERT INTO DEPT VALUES (10,'ACCOUNTING','NEW YORK');
INSERT INTO DEPT VALUES (20,'RESEARCH','DALLAS');
INSERT INTO DEPT VALUES (30,'SALES','CHICAGO');
INSERT INTO DEPT VALUES (40,'OPERATIONS','BOSTON');
COMMIT;



CREATE TABLE SALGRADE
( GRADE number,
LOSAL number,
HISAL number );

INSERT INTO SALGRADE VALUES (1,700,1200);
INSERT INTO SALGRADE VALUES (2,1201,1400);
INSERT INTO SALGRADE VALUES (3,1401,2000);
INSERT INTO SALGRADE VALUES (4,2001,3000);
INSERT INTO SALGRADE VALUES (5,3001,9999);
COMMIT;

select * from emp;

select * from dept;

select * from salgrade;

개발자로서 DB 다루기 
CRUD 작업

Create -> insert
Read  -> select (70%)
Update -> update
Delete  -> delete

실습
Emp (사원 테이블)
Dept (부서 테이블)
Salgrade (급여 등급 테이블)


SELECT  [DISTINCT]   {*, column [alias], . . .}
FROM    table_name
[WHERE    condition]
[ORDER BY  {column, expression} [ASC | DESC]];

*/
--1. 사원테이블에 모든 데이터를 출력하세요
-- (모든 컬럼의 데이터 출력)
-- 쿼리문장은 대소문자를 구분하지 않아요
select * from emp;
SELECT *  FROM EMP;

--2. 특정 컬럼의 데이터 출력하기
select empno, ename , job , sal from emp;

select hiredate , sal from emp;

select empno from emp;

--컬럼에 (가명칭 : alias) 부여 사용가능
select empno 사   번 , ename 이    름
from emp;

--별칭 ("가명칭")  as  권장
select empno as "사    번" , ename as "이  름" 
from emp;

--Oracle : '문자열' (문자열 데이터 대소문자 구분)
--소문자 a , 대문자 A 다른값
select empno,ename from emp where ename='king'; 
select empno,ename from emp where ename='KING'; 

--Oracle : || 결합 연산자(문자)  ('A' || 'B' > 'AB')
--Java (+) > 결합 , 산술 
--Oracle : + (산술 연산자)
--Oracle : 문자열 '문자열' ,   가명칭 부여 "가명칭"
--TIP) ms-sql : + (산술 ,결합)

select '사원의 이름은 :' || ename  as "사원이름"
from emp;

--TIP) 오라클 테이블 대한 기본정보를 보고 싶어요 (타입)
desc emp;
--각 컬럼의 타입(숫자 , 문자 , 날짜) 또는 Null 유형 판단

select empno || ename as "결합" --내부적으로  숫자 -> 문자 자동형변환 
from emp;

-- + 산술
-- || 결합
select 100 + 100 from dual;
select 100 || 100 from dual; --자동 형변환(문자)
select '100' + 100 from dual; --자동 형변환(숫자)
select 'A100' + 100 from dual; --Error

select empno + sal as "empnosal" 
from emp;
--desc emp;

select empno || '-' || ename as "data"
from emp;

--사장님 
--우리 회사에 직종이 몇개나 있나 
--중복 데이터 제거 : 키워드 distinct
select job from emp;

select distinct job from emp;

--SQL문장 : 잘하는 방법 : Table 구조 (컬럼명 , 데이터 구조))
--한국어된 질의(질문)에 대한 연습
select deptno from emp;
select distinct deptno from emp;

select distinct deptno, job from emp order by deptno;
--distinct 원리는 grouping 해서 뽑기 
select distinct job ,deptno from emp order by job;
----------------------------------------------------------------
--오라클 (SQL) 언어
--Java 와 같이 연산자가 있다 
--Java 거의 동일 (% 나머지)  -> 오라클 연산자 함수 제공 (Mod())
--산술( + , - , * , / ....)

--사원테이블에서 사원의 급여를 100달러 인상한 결과를 출력하세요


select empno, ename, sal , sal + 100 as "인상분"
from emp;

--비교연산자
-- > , < , <= , >=
--Java 같다(==) , 할당(=)
--Oracle 같다(=) , !=

--논리연산자
--AND , OR  ,NOT


--SELECT  [DISTINCT]   {*, column [alias], . . .}
--FROM    table_name
--[WHERE   condition]

--조건절 : 이상 , 이하 (=)
--        초과 , 미만
--급여가 3000이상인 사원의  모든 정보를 출력하세요






select *
from emp
where sal >= 3000;

--사번이 7788번인 사원의 사번 , 이름 , 직종  , 입사일을 출력하세요
--select 컬럼을 먼저 기재하지 말고 * 으로 작업
select empno, ename , job , hiredate
from emp
where empno = 7788;

--사원의 이름이 king  인 사원의 사번 , 이름 , 급여를 출력하세요
-- ** 문자열 데이터  대소문자 구분
select *
from emp
where ename = 'king';

select empno, ename, sal
from emp
where ename = 'KING';

--급여가 2000달러 이상이면서 직종이 manager 인 사원의 모든 정보를 출력하세요
select *
from emp
where sal >= 2000 and job='MANAGER';

--급여가 2000달러 이상 이거나 또는 직종이 manager  인 사원의 모든 정보를 출력하세요
select *
from emp
where sal >= 2000 or job='MANAGER';

--질문 : 
--실행순서 
--select    3
--from     1
--where    2
-------------------------------------------------------------------
--오라클 날짜
--오라클 서버 날짜
--활용 : 웹사이트 제작 (sysdate) 
--회원가입 : 가입일 : insert into board(writer,title,content,regdate)
--                   values('홍길동','처음','방가',sysdate)

--Tip) ms-sql > select getdate() ..
select sysdate from dual;

select hiredate from emp;
--오라클 시스템 정보 담고 있는 테이블
select * from SYS.NLS_SESSION_PARAMETERS;
--NLS_LANGUAGE      -> KOREAN
--NLS_DATE_FORMAT	 -> RR/MM/DD
--NLS_TIME_FORMAT	   -> HH24:MI:SSXFF

select * from SYS.NLS_SESSION_PARAMETERS where parameter = 'NLS_DATE_FORMAT';

alter session set nls_date_format='YYYY-MM-DD HH24:MI:SS';

select sysdate from dual; --2017-08-22 14:36:48

--지금의 변경은 DB서버 전체를 변경한 것이 아니고 현재 접속한 kosta 계정 (반영)
--현재 접속자 기준

select hiredate from emp;

--현재 작업 -> nls_date_format='YYYY-MM-DD HH24:MI:SS';
--입사일이 1980년 12월 17일인 사원의 모든 데이터를 출력하세요
--날짜 ('2017-12-12') 문자와 같은 형식으로 처리
select * from emp
where hiredate = '1980-12-17';
--또는
select * from emp
where hiredate = '1980/12/17';

select * from emp
where hiredate = '80-12-17'; -- YYYY-MM-DD 형식이 맞지 않으면 출력안되요

--사원의 급여가 2000이상이고 4000이하인 모든 사원의 정보를 출력하세요
select *
from emp
where sal >= 2000 and sal  <= 4000;

--위 코드는 sal 중복
--연산자 : 컬럼명 between A and B  (= 을 포함)
select *
from emp
where sal between 2000 and 4000;

--사원의 급여가 2000초과 4000미만인 모든 사원의 정보를 출력하세요
select *
from emp
where sal > 2000 and sal  < 4000;

--부서번호가 10번 또는 20번 또는 30번인 사원의 사번 , 이름 , 급여 , 부서번호 출력하세요
select *
from emp
where deptno=10 or deptno=20 or deptno=30;
--연산자
--IN 연산자 : 컬럼명 in (데이터,데이터,....)
select empno, ename, sal , deptno 
from emp
where deptno in(10,20,30); --> deptno=10 or deptno=20 or deptno=30

--부서번호가 10번이 아닌 사원의 모든 정보를 출력하세요
select * from emp where deptno != 10;

--부서번호가 10번 그리고 20번이 아닌 사원의 모든 정보를 출력하세요
select * 
from emp
where deptno != 10 and deptno != 20;

--IN 연산자  (or ,,, or ,,,)
--부정  : NOT IN (and ,,, and ,,,,)
select *
from emp
where deptno not in(10,20); --deptno != 10 and deptno != 20;

--DB : 데이터가 없다 > null
--TODAY POINT : null (필요악)
/*
create table member(
  userid varchar2(20) not null,
  name varchar2(20) not null,
  hobby varchar2(20)   --default null (null값을 허용하겠다) 값이 안들어 와도 되 
);

create table member(
  userid varchar2(20) not null, --필수 입력
  name varchar2(20) not null,
  hobby varchar2(20)   --추가입력 --default null (null값을 허용하겠다) 값이 안들어 와도 되 
);
insert into member(userid,hobby) values('hong','game'); --error name cannot insert NULL 
insert into member(userid,name) values('hong','홍길동');
insert into member(userid,name,hobby) values('hong','홍길동','game');
commit;

select * from member;
*/

desc emp;
select sal, comm  from emp;

--수당을 받지 않는 모든 사원 정보를 출력하세요 (comm 데이터가 null 인 데이터 출력)
select * 
from emp
where comm = null; --이런 구문은 존재하지 않아요

--null 처리
--null 비교는 : is null , is not null
select *
from emp
where comm is null;

--반대
select *
from emp
where comm is not null;


--사원테이블에서 사번 , 이름 , 급여 , 수당 , 총급여를 출력하세요
--총급여 정의 (급여 + 수당)
select empno, ename, sal , comm, sal + comm as "총급여"
from emp;

--POINT :
--null 과의 모든 연산은 결과가 : null
--null 처리 하기 위한 전용 함수 : nvl() , nvl2()
--nvl(컬럼명,치환값) > null을 만나면 치환값으로 바꾸어라 
--ms-sql : convert()
--my-sql : IFNULL()

select 100 + null from dual;
select 100 + nvl(null,0) from dual;

select 100 + nvl(comm,0) 
from emp;


select empno, ename, sal , comm, sal + nvl(comm,0) as "총급여"
from emp;


--사원의 급여가 1000이상이고 수당을 받지 않는 사원의  사번 ,이름 ,직종 ,급여
--수당을 출력하세요



select empno, ename, job , sal , comm
from emp
where sal >= 1000 and comm is null;

-------------------------------------------------------------------------
--DQL(data query language) : SELECT
--DDL(create , alter , drop) : 객체 생성 , 수정 , 삭제
create table board(
  boardid number not null, --필수입력
  title varchar2(50) not null, --한글 25자 , 영문(특수, 공백) 50자
  content varchar2(2000) not null,
  hp varchar2(20) --null 허용
);

select * from board;
desc board;

--insert , update , delete 작업 (commit , rollback) 실행

insert into board(boardid, title, content) 
values(100,'오라클','넘 쉽다');

select * from board;
commit; --실반영


insert into board(boardid, title, content) 
values(200,'자바','이젠 우습다');
select * from board;
--잘못한 것 같은데
rollback;

select * from board;

select title , content , nvl(hp,'EMPTY') as "hp"
from board;

--nvl() 함수 > 숫자 , 문자 , 날짜 적용가능하다
-------------------------------------------------------------------------
--문자열 데이터
--검색(like 연산자)
--문자열 패턴 검색 연산자 (like)

--우편번호  검색 (동검색) -> 역삼이라는 단어가 들어있는 모든 주속 검색
--특정 문자열 검색

--like 연산자 (와일드 카드 문자( % 모든 것 , _ 한문자) 조합
select ename 
from emp
where ename like '%A%';

select ename 
from emp
where ename like 'A%';

select ename 
from emp
where ename like '%S';


select ename 
from emp
where ename like '%LL%';


select ename 
from emp
where ename like '%A%A%';

select ename 
from emp
where ename like '_A%'; --_한문자

select ename 
from emp
where ename like '_a%';  --문장열은 대소문자 구분

--오라클 과제(regexp_like) : 정규표현 검색
--select * from emp  where regexp_like (ename,'[A-C]');
--조사 발표 (JAVA 같이 발표)

---------------------------------------------------------------
--데이터 정렬하기
--order by 컬럼명 : 문자 , 숫자 , 날짜 
--오름차순 : 낮은순 : asc
--내림차순 : 높은순 : desc

select * from emp order by sal; --default asc 생략
select * from emp order by sal asc;

--급여를 많이 받는 순으로 데이터 출력하세요
select * from emp order by sal desc;

--입사일이 가장 늦은 순으로 정렬해서 사번 , 이름 , 급여 ,입사일을 출력하세요
select empno, ename, sal , hiredate
from emp
order by hiredate desc;

/*
실행순서
select      3   
from       1
where      2
order by    4 (select 결과를 저장) 
*/

select empno, ename ,sal , job , hiredate
from emp
where job='MANAGER'
order by hiredate desc;



--문제
select job, deptno
from emp
order by job asc , deptno desc ; --grouping




select deptno , job
from emp
order by deptno desc , job asc ;
-----------------------------------------------------------------------
--연산자
--합집합(union) : 테이블과 테이블의 데이터를 합치는 것 (중복값은 배제)
--합집합(union all) : 중복값 허용

create table UTA(name varchar2(20));

insert into UTA(name) values('AAA');
insert into UTA(name) values('BBB');
insert into UTA(name) values('CCC');
insert into UTA(name) values('DDD');
commit;

select * from uta;

create table UT(name varchar2(20));

insert into UT(name) values('AAA');
insert into UT(name) values('BBB');
insert into UT(name) values('CCC');
commit;

select * from ut;

-----------------------------------------
select * from ut  
union              --중복값 배제
select * from uta;

select * from ut
union all             --중복허용
select * from uta;

--* union 규칙
--1. 대응대는 컬럼의 [타입] 동일
select empno, ename from emp
union
select deptno, dname from dept;





--2. 대응대는 컬럼의 개수가 일치 (해결방법 : null)
select empno, ename, job ,sal from emp
union
select deptno, dname ,loc ,null from dept;


select * from dept;

--[여기까지 기본 select 구문 END  : 단일테이블 ]
-------------------------------------------------------------------------
--[오라클 함수 : Oracle.pdf(49 page)]
/*
단일 행 함수의 종류
1)  문자형 함수 : 문자를 입력 받고 문자와 숫자 값 모두를 RETURN할 수 있다.
2)  숫자형 함수 : 숫자를 입력 받고 숫자를 RETURN한다.
3)  날짜형 함수 : 날짜형에 대해 수행하고 숫자를 RETURN 하는 MONTHS_BETWEEN 함수를
                 제외하고 모두 날짜 데이터형의 값을 RETURN한다.
4)  변환형 함수 : 어떤 데이터형의 값을 다른 데이터형으로 변환한다. (POINT)
5)  일반적인 함수 : NVL, DECODE
*/
--[문자열 함수]
select initcap('the super man') from dual; --The Super Man

select lower('AAA') , upper('aaaa') from dual;

select ename, lower(ename) as "ename" from emp;

select * from emp where lower(ename) = 'king';

--문자의 개수 (length) : point
select length('abc') from dual;

select length('홍길동') from dual;

select length('a홍 b 길동c') from dual;

--concat 함수  (결합연산자 ||)
select 'a' || 'b' from dual;

select concat('a','b') from dual;

select concat(ename,job) from emp;

select ename || '   ' || job || '입니다' 
from emp;

--부분문자열 추출하기
--java (substring)
--Oracle(substr)

select substr('ABCDE',2,3) from dual;
select substr('ABCDE',1,1) from dual;
select substr('ABCDE',3,1) from dual;

select substr('ABCDE',3) from dual;
select substr('ABCDE',-2,1) from dual;
select substr('ABCDE',-2,2) from dual;

--Quiz
/*
사원테이블에서 ename 컬럼 데이터에 대해 첫글자는 소문자로
나머지 문자는 대문자로 출력하되 하나의 컬럼으로 출력하세요





--컬럼의 가명칭 : fullname
--첫글자와 나머지 문자 사이에 공백을 넣으세요
--Ex) SMITH -> s MITH

*/

select lower(substr(ename,1,1)) from emp;
select upper(substr(ename,2)) from emp;

select  lower(substr(ename,1,1)) || ' ' || upper(substr(ename,2)) as "fullname"
from emp;

--LPAD , RPAD (채우다)
select lpad('ABC',10,'*') from dual;
select rpad('ABC',10,'$') from dual;

--Quiz
--사용자 비번 : hong1006
--화면 : ho****** 출력하고 싶어요
select rpad(substr('hong1006',1,2),length('hong1006'),'*') as "password"
from dual;

--emp 테이블이 ename 컬럼의 데이터 출력 앞글자만 출력하고 나머지 글자는 '*' 표현
select rpad(substr(ename,1,1),length(ename) , '*') as "ename" from emp;

create table member2(
  id number,
  jumin varchar2(14)
);
insert into member2(id,jumin) values(100,'123456-1234567');
insert into member2(id,jumin) values(200,'234567-1234567');
commit; --실제 반영

select * from member2;
--Quiz
--출력결과가 (id, jumin)  하나의 컬럼으로
--100 : 123456-******* as "jumin"
--200 : 234567-******* as "jumin"




select id || ' : ' || rpad(substr(jumin,1,7),length(jumin),'*') as "jumin" 
from member2;




--RTRIM함수
--[오른쪽 문자]를 [지우는] 함수
  select rtrim('MILLER','ER') from dual;
--LTRIM함수
--[왼쪽 문자]를 [지우는] 함수
  select ltrim('MILLER','M') from dual;

--치환함수(replace)
select replace('ABCDE','A','와우') from dual;

select ename, replace(ename,'A','와우') as "ename"
from emp;

----------[문자열 함수 END]-------------------------
--[숫자 함수]
--Round (반올림 함수)
--Trunc (절삭함수)
--나머지 함수 (Mod() 
-- -3  -2  -1 0(정수) 1  2  3
select round(12.345,0) as "R" from dual;
select round(12.567,0) as "R" from dual; --반올림 13

select round(12.345,1) as "R" from dual; --12.3
select round(12.355,1) as "R" from dual; --12.4

select round(12.345,-1) as "R" from dual; -- 10
select round(15.345,-1) as "R" from dual; -- 20
select round(12.345,-2) as "R" from dual; -- 0

--trunc (반올림하지 않고 잘라 버려요)
-- -3  -2  -1 0(정수) 1  2  3
select trunc(12.345,0) as "T" from dual;
select trunc(12.567,0) as "T" from dual; --12 (반올림 하지 않아요)

select trunc(12.345,1) as "T" from dual;
select trunc(12.789654654,1) as "T" from dual;

--나머지 
select 12/10 from dual;

select mod(12,10) from dual; --나머지

select mod(0,0) from dual; --0

--기타
select power(2,3) from dual;
--------------------[숫자함수 END]-------------------
--[날짜 함수] : 모든 시스템은 날짜 표현
/*
날 짜 연 산       결  과     설  명
Date + Number      Date      일수를 날짜에 더합니다.
Date - Number      Date      날짜에서 일수를 뺍니다.
Date - Date         일수     어떤 날짜에서 다른 날짜를 뺍니다
Date + Number / 24  Date     시간을 날짜에 더합니다.
*/
select * from nls_session_parameters;
alter session set nls_date_format='YYYY-MM-DD HH24:MI:SS';

select sysdate from dual;

select hiredate from emp;

--주의사항(POINT)
--날짜 + 숫자 => 날짜
--날짜 - 숫자 => 날짜
--날짜 - 날짜 => 숫자

select months_between('2017-2-22','2016-2-22') from dual;

select months_between(sysdate,'2010-1-1') from dual;

select round(months_between(sysdate,'2010-1-1'),1) from dual;

select sysdate + 100 from dual;

--Quiz
/*
1.사원테이블에서 사원들의 입사일에서 현재(sysdate) 까지의 근속월수를 구하세요
--단 근속월수는 정수 (나머지는 잘라 버리세요)

2.한달이 31일 이라고 가정하고 근속월수를 구하세요 (정수 반올림 처리)

*/

select ename , hiredate , trunc(months_between(sysdate,hiredate),0) as "근속월"
      , round((sysdate - hiredate) / 31,0) as "근속월2"
from emp;

-----------------[날짜 함수 END]-----------------------------------------
--1. 문자함수
--2. 숫자함수
--3. 날짜함수 
--교재활용

-------------------------------------------------------------------------
--*************[ 변환함수 ] POINT ****************************************
--Oracle : 문자 , 숫자 , 날짜
--to_Char() : 문자로변환(70%) : 날짜 -> 문자 , 숫자 -> 문자 
--to_date() : 날짜로 변환 : 문자 -> 날짜
--to_number() : 숫자로 변환 : 문자 -> 숫자

--오라클 기본 타입
--create table (컬럼명 타입정보); create table member(age number); 100건
--java > class member(int age ...) > member m = new member(); 1건 
--java > ArrayList<member> members = new ArrayList<>(); members.add(new member());
 
--Oracle
--문자타입
--char(20)    : 20byte : 한글 10 , 영문자 , 특수, 공백 20자 > 고정길이문자열
--varchar2(20) : 20byte : 한글 10 , 영문자 , 특수, 공백 20자 >가변길이문자열
 
--char(20) -> '홍길동' : 공간크기 20byte
--varchar2(20) -> '홍길동' : 공간크기 6byte
 
--char(2) : '남' , '여' 만 데이터로 : 고정길이를 갖는 데이터는 char 권장
--varchar2(2) 같은 것 아닌가요
 
--성능 char 검색 속도 우선
--TIP) 데이터 길이 고정 : char
 
--대한민국 (영문 ,한글 혼용)
--unicode : (2byte) : 영문자 , 특수 , 공백 한글 상관없이 한자 2byte
--Oracle unicode 지원 하는 타입
 
--varchar2(20) : 

--nchar(2) : 2개 문자 (2*2 > 4byte)
--nvarchar2(20):  20 개수 > 총 타입 20 * 2 > 40Byte 
--한글 20자, 영문 20자

create table test(
 col1 char(20),
 col2 varchar2(20),
 col3 nchar(2),
 col4 nvarchar2(10),
 col5 number,
 col6 number(5),
 col7 number(10,3) --소수부 정의
);

desc test;

insert into test(col3) values('AA');
insert into test(col3) values('한글');
select * from test;

insert into test(col5) values(100000000000);
select * from test;

insert into test(col6) values(100000000000); --5자리 ....

insert into test(col6) values(1000); 

select * from test;

insert into test(col7) values(3.14); 

insert into test(col7) values(2121313.14989949491419461);  --반올림 처리 
select * from test;

-------------------------------------------------------------------
--1. to_number() : 숫자로 변환 함수(문자 -> 숫자)

select  1 + 1 from dual;

select '1' + 1 from dual; --문자 '1' 숫자로 자동 형변환

select to_number('1') + 1 from dual;

select '100' + '100' from dual;

select to_number('100') + to_number('100') from dual;

-----------------------------------------------------------------
--2 to_char() : 숫자 -> 문자 , 날짜 -> 문자

--날짜 > 문자 (표기형식)
select sysdate from dual;
--2017-08-23 11:35:41 내가 원하는 형태 바꾸고 싶어요
--YYYY
--YY
--MM
--DD
--DAY 요일
--DY 요일약어

select sysdate || '일' from dual; --자동 형변환 (sysdate 날짜 -> 문자)
--원칙
select to_char(sysdate) || '일' from dual;

select sysdate ,
      to_char(sysdate,'YYYY') || '년' as "YYYY",
      to_char(sysdate,'YEAR'),
      to_char(sysdate,'MM'),
      to_char(sysdate,'DD'),
      to_char(sysdate,'DAY'),
      to_char(sysdate,'DY')
from dual;      
          
--Quiz
--입사월이 12월인 사원들의 사번 , 이름 , 입사일 , 입사년도 , 입사월을 출력하세요
select empno, ename, hiredate , to_char(hiredate,'YYYY') , to_char(hiredate,'MM')
from emp
where to_char(hiredate,'MM') = '10';

select empno , ename, to_char(hiredate,'YYYY MM DD') as "일자"
from emp;

select empno , ename, to_char(hiredate,'YYYY"년" MM"월" DD"일"') as "일자"
from emp;

------------------------------------------------------------------------
--to_char(숫자,'형식') > 숫자형식 문자 만들기
--why : 100000(숫자) > $10000(문자) > 1,000,000(문자)

select '>' || to_char(12345,'9999999999') || '<' from dual; --10자리 표현
select '>' || to_char(12345,'0000000000') || '<' from dual; --10자리 나머지 0으로 채움
select '>' || to_char(12345,'$9999999999') || '<' from dual;

select '>' || to_char(12345,'$9,999,999,999') || '<' from dual;

select empno ,ename , to_char(sal,'$999,999') from emp
where deptno=10
order by sal desc;

/*
***HR 계정으로 접속 해서 ....****
사원테이블에서 사원의 이름은 (last_name, first_name) 합쳐서 fullname 별칭 부여하고 
입사일은  YYYY-MM-DD 형식으로 출력하고 연봉(*12)을 구하고 연봉의 10%(연봉 *1.1) 인상분 
구한값을 출력하되 1000단위 콤마 처리 해서 출력하세요
단 2005년 이후 입사자들만 출력하세요 그리고 연봉이 높은 순으로 출력하세요
*/
select * from employees;

select employee_id,
      first_name || last_name as "fullname" ,
      to_char(hire_date,'YYYY-MM-DD') as "hire_date",
      salary,
      salary * 12 as "연봉",
      to_char((salary * 12) * 1.1 ,'$9,999,999,999') as "인상분" ,
      hire_date
from employees
where to_char(hire_date,'YYYY') >= '2005'
order by "연봉" desc;  --가명칭을 order by 절에 사용가능

----------------------------------------------------------------
--to_date() 
--문자 -> 날짜
select to_date('2016-12-12','YYYY-MM-DD') from dual;

select '2016-12-12' + 100 from dual; --error  (주의)

select to_date('2016-12-12','YYYY-MM-DD') + 100 from dual;

-------------------------------------------------------------------------
--[일반 함수] 
--프로그램적인 성향이 강하다
--nvl() , nvl2() -> null 처리 함수
--decode함수 -> java if문
--case 함수 -> java switch 문


select comm, nvl(comm,0) from emp;

create table t_emp(
  id number(6),
  job varchar2(20)
);

insert into t_emp(id,job) values(100,'IT');
insert into t_emp(id,job) values(200,'SALES');
insert into t_emp(id,job) values(300,'MGR');
insert into t_emp(id) values(400);
insert into t_emp(id,job) values(500,'MGR');
commit;

select * from t_emp;

--1.nvl()
select id , nvl(job,'empty') from t_emp;

--2.nvl2() , null 처리
select id, job , nvl2(job,'AAA','BBB') from t_emp;
--job 컬럼에 null 아닌 컬럼의 데이터는 'AAA' null인 데이터는 'BBB'

select id, job , nvl2(job,job || '입니다','empty') from t_emp;

--DECODE POINT (SQL 은 제어문이 없다 if , switch )
--DECODE(표현식, 조건1 , 결과1 , 조건2 , 결과2 , .....)
--통계식 표현 (통계 데이터 표현)
select id, job , decode(  id,100,'IT....',
                          200,'SALES....',
                          300,'MGR....',
                          'ETC...' ) as "decodejob"
from t_emp;     

select job, decode(job,'IT',1) from t_emp;
--decode 통계 정보 활용
select count(decode(job,'IT',1)) as "job" , count(decode(job,'SALES',1)) as "sales" ,  count(decode(job,'MGR',1)) as "mgr"
from t_emp
group by job;


select * from t_emp;

/*
  emp 테이블에서 부서번호가 10 '인사부' , 20 '관리부' , 30 '회계부' 나머지 부서는
  '기타부서' 라고 하는 데이터를 출력해 보세요 
  decode  사용해서
  
*/
select empno , ename, deptno , decode(deptno, 10 , '인사부',
                                            20 , '관리부',
                                            30 , '회계부',
                                                 '기타부서')  as "부서이름"
from emp
order by deptno;

--Quiz
create table t_emp2(
 id number(2),
 jumin char(7)
);
insert into t_emp2(id,jumin) values(1,'1234567');
insert into t_emp2(id,jumin) values(2,'2234567');
insert into t_emp2(id,jumin) values(3,'3234567');
insert into t_emp2(id,jumin) values(4,'4234567');
insert into t_emp2(id,jumin) values(5,'9234567');
commit;

select * from t_emp2;
/*
t_emp2 테이블에서 id , jumin 데이터를 출력하되 jumin 컬럼의 앞자리가 1 이면 남성
2이면 여성 , 3이면 중성 그 외는 기타 로 출력하세요
출력되는 컬럼명은 gender  로 하세요

*/

select id, decode(substr(jumin,1,1) , 1 ,'남성',
                                 2 ,'여성',
                                 3 ,'중성',
                                    '기타' ) as "gender"
from t_emp2;

--난이도 중급 
--java) if() {  if() {} } : if안에 if 가능
--oracle) decode( decode () )

/*
  부서번호가 20번인 사원중에서 SMITH 라는 이름을 가진 사원이라면 HELLO 문자 출력하고
  부서번호가 20번인 사원중에서 SMITH 라는 이름을 가진 사원이 아니라면 WORLD  문자 출력
  부서번호가 20번인 사원이 아니라면 ETC 문자를 출력하세요
  
  20 , SMITH  , HELLO
  20 , MILLER , WORLD
  10 , KING   , ETC
  20 , KIM    , WORLD
*/
select deptno , ename , decode(deptno,20,
                                          decode(ename,'SMITH','HELLO',
                                                         'WORLD')
                             ,'ETC') as "decode"
from emp;

--CASE 문
--java (switch)
/*
  CASE 조건 WHEN 결과1 THEN 출력1
            WHEN 결과2 THEN 출력2
            WHEN 결과3 THEN 출력3
            WHEN 결과4 THEN 출력4
            ELSE 출력5
  END "컬럼명"

*/
create table t_zip(
 zipcode number(10),
 region varchar2(20)
);
insert into t_zip(zipcode) values(2);
insert into t_zip(zipcode) values(31);
insert into t_zip(zipcode) values(32);
insert into t_zip(zipcode) values(33);
insert into t_zip(zipcode) values(41);
commit;

select * from t_zip;

select '0' || to_char(zipcode),
       case zipcode when 2 then '서울'
                   when 31 then '경기'
                   when 32 then '강원'
                   when 33 then '대전'
                   when 41 then '제주'
                   else '기타지역'
       end "regionname"
from t_zip;

/*
사원테이블에서 사원급여가 1000달라 이하면 4급
1001 달러 2000달러 이하면 3급
2001 달러 3000달러 이하면 2급
3001 달러 4000달러 이하면 1급
4001 달러 이상이면 특급을 부여하는 데이터를 출력하세요

1. case  컬럼명  when 결과 then 출력
2. case when 컬럼명 조건비교 then 
  ex) sal < 2000
*/
select case when sal <= 1000 then '4급'
            when sal between 1001 and 2000 then '3급'
            when sal between 2001 and 3000 then '2급'
            when sal between 3001 and 4000 then '1급'
            else '특급' 
      end "급여등급"  , empno , ename, sal
from emp;
-----------------------------------------------------------------------------------
--문자함수 -> 숫자함수 -> 날짜함수 -> 변환함수(to_char()) ->일반함수(nvl() ~ case)
-- -> 집계함수 

--[ 집계합수 ]
--1. count()
--2. sum()
--3. avg()
--4. max()
--5. min()
--등등 ....

--POINT
--집계함수는 반드시 group by 절과 같이 사용
--1. key point : 모든 집계함수는 null 무시한다
--2. key point : select 절에 집계함수 외에 다른 컬럼이 오면 반드시 group by 절에 그 컬럼 명시


--count(*) , count(컬럼명)
select count(*) from emp; -- row수 반환

select count(empno) from emp; --empno 컬럼의 데이터 건수

select count(comm) from emp; --6건 (null 데이터 무시)

select comm from emp;

select count(nvl(comm,0)) from emp; --14건 데이터 

--급여의 합
select sum(sal) from emp; --급여의 합
select round(avg(sal),0) from emp; --2073 평균급여

--사장님 회사 수당이 총 얼마 지출 (평균이 얼마지)
select sum(comm) as "sum" from emp; --4330
select trunc(avg(comm),0) as "avg" from emp; --721

--평균 급여 : 721 
select (300+200+30+300+3500+0) / 6 from dual;
 
select comm from emp;
--null 값이 포함된 인원도 같이 나눈다
select sum(comm) / 14 from emp; --309 
select sum(comm) / count(*) from emp; --309
--권장





select avg(nvl(comm,0)) from emp;
--오류(회사의 규칙 : 받는 인원 기준 , 전체 사원수 기준) 
-------------------------------------------------------------------

select max(sal) from emp;

select min(sal) from emp;

--집계함수는 return 값 1개 입니다
select count(sal), avg(sal) , sum(sal) , max(sal) , min(sal) from emp;
--------------------------------------------------------------------
select * from emp order by deptno;

--부서별 평균 급여를 구하고 싶어요 





select deptno, avg(sal)
from emp
group by deptno;

--아래 쿼리 문법적(0) , 의미상 필요없는 함수 적용
select empno , sum(sal)
from emp
group by empno; --집계(중복 데이터가 없으면 의미 없다)

--직종별 평균 급여를 구하세요
select job , avg(sal) , sum(sal) ,max(sal) ,min(sal) ,count(sal)
from emp
group by job;

--grouping 원리
--distinct 컬럼명1 , 컬럼명2
--order by 컬럼명1 , 컬럼명2
--group by > group

--부서별 , 직종별 급여의 합을 구하세요




select deptno , job , sum(sal) ,count(sal)
from emp
group by deptno , job
order by deptno;

--실행순서
/*
select            4 
from             1
where            2
group by         3
order by          5
*/



--직종별 평균급여가 3000달러 이상인 사원의 직종과 평균급여를 구하세요
--조건 : 직종별 평균급여 >= 3000  where 시점 평균급여를 구할 수 없다
--조건을 거는 시점 : group by  이후 > having 절 (group by) 조건절 
select job,  avg(sal) as "avgsal"
from emp
--where deptno != 10
group by job
having avg(sal) >=3000;


/*
단일 테이블 select 
select           5
from            1
where           2 
group by        3 
having          4   
order by        6
*/

--사원테이블에서 직종별 합을 출력하되 수당은 지급 받고 급여의 합이 5000이상인 사원들의 목록을 출력하되
--급여의 합이 낮은 순으로 출력하세요
select job , sum(sal) as "sumsal"
from emp
where comm is not null
group by job
having sum(sal) >= 5000
order by "sumsal" asc;


--사원테이블에서 부서 인원이 4명보다 많은 부서의 부서번호 , 인원수 , 급여의 합을 출력하세요
select deptno , count(*) as "부서별 인원" , sum(sal) as "부서별 급여 합"
from emp
group by deptno
having count(*) > 4;
--사원테이블에서 직종별 급여의 합이 5000를 초과하는 직종과 급여의 합을 출력하세요
--단 판매직종(SALESMAN)은 제외하고 급여합으로 내림차순 정렬하세요
select job , sum(sal) as "sumsal"
from emp
where job != 'SALESMAN'
group by job
having sum(sal) > 5000
order by "sumsal" desc;
-------------------------------------------------------------------------
alter session set nls_date_format='YYYY-MM-DD HH24:MI:SS';

--[조인(JOIN)] : 다중테이블에서 데이터를 검색하는 방법
--Oracle.pdf(p85)
--종류
--1. 등가조인(equi join) => 70%
--원테이블과 대응대는 테이블에 있는 컬럼의 데이터를 1:1 매핑
--[ANSI  문법]
--문법 : join  on ~조건절
--문법 : [inner] join on ~조인의 조건절


--2. 비등가조인(non-equi join) => 의미만 존재 => 문법 등가조인
--원테이블과 대응대는 테이블에 있는 컬럼이 1:1 매핑되지 않는 경우
--ex) emp , salgrade : 사원의 등급 검색 컬럼 2개 사용 (losal , hisal)  


--3.outer join(equi join + null) => equi join null 처리 안되요
--outer join (두개의 테이블에서 주 , 종 관계 파악)
--문법 : left outer join  (왼쪽 주 , 오른쪽 종)
--      right outer join  (오른쪽 주 , 왼쪽 종)
--      full outer join   (left , right join > union 하면)


--4. self join (자기참조) => 의미만 존재 => 문법 등가조인
--ex) emp 테이블에서 smith 관리자 이름은 무었입니까
--하나의 테이블안에서 컬럼이 다른 컬럼을 참조하는 경우
---------------------------------------------------------------------
--조인 실습 테이블 구성

create table M (M1 char(6) , M2 char(10));
create table S (S1 char(6) , S2 char(10));
create table X (X1 char(6) , X2 char(10));

insert into M values('A','1');
insert into M values('B','1');
insert into M values('C','3');
insert into M values(null,'3');
commit;

insert into S values('A','X');
insert into S values('B','Y');
insert into S values(null,'Z');
commit;

insert into X values('A','DATA');
commit;

select * from m;
select * from s;
select * from x;

-------------------------------------------------------------------------
--등가조인(equi join)

--oracle join 문법 (권장하지 않아요)
select m.m1 ,  m.m2 , s.s2
from m , s
where m.m1 = s.s1;




select m.m1 , m.m2 , s.s2
from m , s
where m.m1 = s.s1;

--추가적인 조건 (join 조건 , from 절의 조건인인 모호)
select m.m1 , m.m2 , s.s2
from m , s
where m.m1 = s.s1 and m.m1 ='A'; 



--ANSI 문법 (무조건)
select m.m1 , s.s2
from m join s
on m.m1 = s.s1;

--조인 요령 (select 모든 것) select * ... (필요한 컬럼만 가져오자)

--deptno 이름의 컬럼이 양쪽 테이블 존재 :문제 (테이블.컬럼명)
select emp.empno,
      emp.ename,
      emp.deptno,
      dept.dname
from emp join dept
on emp.deptno = dept.deptno;

--2개 , 3개 , 4개 , 5개 ........

--Oracle join (sql join) 문법
select *
from m, s ,x
where m.m1 = s.s1 and s.s1 = x.x1;

--ANSI 문법 (권장)
select *
from m join s on m.m1 = s.s1
        join x on s.s1 = x.x1;
--      join y on x.x1 = y.y1

--테이블이름 길어서 .... (조인시 테이블이름 가명칭)
select *
from emp join dept
on emp.deptno = dept.deptno;

select e.empno , --주석
      e.ename , 
      d.deptno , 
      d.dname
from emp e join dept d
on e.deptno = d.deptno;

--[HR 계정으로 이동]
select * from employees;
select * from departments;
select * from locations;

--1.  사번 , 이름(last_name) , 부서번호 , 부서이름 을 출력하세요
select e.employee_id , e.last_name , e.department_id , d.department_name 
from employees e join departments d
on e.department_id = d.department_id
order by e.employee_id;

--위 쿼리는 문제 : 107명 > 출력 106명 (누군가 누락)
select * from employees;

--2. 사번 , 이름 , 부서번호 , 부서명 , 지역코드 , 도시명 출력하세요
--3개 테이블 조인

select e.employee_id , e.last_name , e.department_id , d.department_name ,d.location_id , l.city
from employees e join departments d on e.department_id = d.department_id
     join locations l on d.location_id = l.location_id;

-----------------------------------------------------------------------------------
--비등가 조인 : 원테이블과 대응대는 테이블에 있는 컬럼이 1:1 매핑되지 않는 경우
select * from emp;
select * from salgrade;

--사번 , 이름 , 급여 , 급여등급(salgrade)를 출력하세요
select e.empno , e.ename , e.sal , s.grade
from emp e join salgrade s
on e.sal between s.losal and s.hisal; 

-----------------------------------------------------------------------------------
--outer join
-- (join + null)

--left outer join
--right outer join
--full outer join

--내부적으로 등가조인을 실행하고 (주 , 종관계를 파악하고)
--주가 되는 테이블에 남아있는 데이터를 가지고 온다
select *
from m join s
on m.m1 = s.s1;


select *
from m left outer join s  --주테이블 m
on m.m1 = s.s1;

select *
from m right outer join s --주테이블 s
on m.m1 = s.s1;


select *
from m full outer join s
on m.m1 = s.s1;

--[HR 계정으로 이동]
select count(*) from employees; --107명
--1.  사번 , 이름(last_name) , 부서번호 , 부서이름 을 출력하세요
select e.employee_id , e.last_name , e.department_id , d.department_name 
from employees e join departments d
on e.department_id = d.department_id
order by e.employee_id;

-- 위 쿼리 106명  > Grant 누락 > 부서번호 null
-- 107명이 나오도록 (outer join)
select e.employee_id , e.last_name , e.department_id , d.department_name 
from employees e left outer join departments d
on e.department_id = d.department_id
order by e.employee_id;
--178	Grant		데이터 나옴

---------------------------------------------------------------------------
--self join (의미) =>  문법 등가조인
--하나의 테이블에서 컬럼이 다른 컬럼을 참조하는 경우
--1. 사원테이블에서 사번 , 이름 , 관리자사번 , 관리자이름을 출력하세요
select e.empno , e.ename ,m.empno, m.ename
from emp e join emp m  -- 별칭을 사용해서 테이블 2개 있는 것처럼
on e.mgr = m.empno;


--데이터 13건
select * from emp where mgr is null;

--king 포함된 14명 사원이 나오도록 출력하세요

select e.empno , e.ename ,m.empno, m.ename
from emp e left join emp m  -- 별칭을 사용해서 테이블 2개 있는 것처럼
on e.mgr = m.empno;


--실수 (row * row 수) 모든 가지수 ...
select * from m , s;

-------------------------------------------------------------------------
--30분 kosta 계정 에서(직위 , 직종 같은 표현으로)
-- 1. 사원들의 이름, 부서번호, 부서이름을 출력하라.
SELECT E.ENAME, E.DEPTNO, D.DNAME
FROM EMP E  join DEPT D
on E.DEPTNO=D.DEPTNO;
 
-- 2. DALLAS에서 근무하는 사원의 이름, 직위, 부서번호, 부서이름을
-- 출력하라.
SELECT E.ENAME, E.JOB, D.DEPTNO, D.DNAME
FROM EMP E  join DEPT D
on E.DEPTNO=D.DEPTNO
WHERE  D.LOC='DALLAS';
 
-- 3. 이름에 'A'가 들어가는 사원들의 이름과 부서이름을 출력하라.
SELECT E.ENAME, D.DNAME
FROM EMP E inner join DEPT D
on D.DEPTNO=E.DEPTNO
WHERE  E.ENAME LIKE '%A%';
--WHERE Regexp_like(E.ENAME,'^A'); 
-- 4. 사원이름과 그 사원이 속한 부서의 부서명, 그리고 월급을
--출력하는데 월급이 3000이상인 사원을 출력하라.
SELECT E.ENAME, D.DNAME, E.SAL ,D.DNAME
FROM EMP E inner join DEPT D
on E.DEPTNO=D.DEPTNO
where E.SAL>=3000;
 
-- 5. 직위(직종)가 'SALESMAN'인 사원들의 직위와 그 사원이름, 그리고
-- 그 사원이 속한 부서 이름을 출력하라.
SELECT E.JOB, E.ENAME, D.DNAME
FROM EMP E inner join DEPT D
on E.DEPTNO=D.DEPTNO
where E.JOB='SALESMAN';
 
-- 6. 커미션이 책정된 사원들의 사원번호, 이름, 연봉, 연봉+커미션,
-- 급여등급을 출력하되, 각각의 컬럼명을 '사원번호', '사원이름',
-- '연봉','실급여', '급여등급'으로 하여 출력하라.
--(비등가 ) 1 : 1 매핑 대는 컬럼이 없다
SELECT E.EMPNO AS "사원번호",
           E.ENAME AS "사원이름",
          E.SAL*12 AS "연봉",
           --E.SAL*12+NVL(COMM,0) AS "실급여",
          E.SAL*12+COMM AS "실급여",
           S.GRADE AS "급여등급"
FROM EMP E inner join SALGRADE S
on E.SAL BETWEEN S.LOSAL AND S.HISAL
where E.Comm is not null;
 
-- 7. 부서번호가 10번인 사원들의 부서번호, 부서이름, 사원이름,
-- 월급, 급여등급을 출력하라.
SELECT E.DEPTNO, D.DNAME, E.ENAME, E.SAL, S.GRADE
FROM EMP E   join DEPT D
on E.DEPTNO=D.DEPTNO
inner join SALGRADE S
on E.SAL BETWEEN S.LOSAL AND S.HISAL
WHERE E.DEPTNO=10;
 
SELECT * FROM SALGRADE;
 
 
-- 8. 부서번호가 10번, 20번인 사원들의 부서번호, 부서이름,
-- 사원이름, 월급, 급여등급을 출력하라. 그리고 그 출력된
-- 결과물을 부서번호가 낮은 순으로, 월급이 높은 순으로
-- 정렬하라.
SELECT E.DEPTNO, D.DNAME, E.ENAME, E.SAL, S.GRADE
FROM EMP E  join DEPT D
     on E.DEPTNO=D.DEPTNO
     join SALGRADE S
     on E.SAL BETWEEN S.LOSAL AND S.HISAL
WHERE  E.DEPTNO<=20 --WHERE E.DEPTNO IN (10,20)  -- e.deptno = 10 or 
ORDER BY E.DEPTNO ASC,  E.SAL DESC;







-- 9. 사원번호와 사원이름, 그리고 그 사원을 관리하는 관리자의
-- 사원번호와 사원이름을 출력하되 각각의 컬럼명을 '사원번호',
-- '사원이름', '관리자번호', '관리자이름'으로 하여 출력하라.
--SELF JOIN (자기 자신테이블의 컬럼을 참조 하는 경우)
 
SELECT E.EMPNO, E.ENAME , M.EMPNO, M.ENAME
FROM EMP E  left outer JOIN EMP M
ON e.MGR = m.EMPNO;

--------------------------------------------------------------------------------
--[subquery ] Oracle.pdf(100 page)
--Sql 꽃 > 만능 해결사 

--subquery 기준으로 query 작성 > 함수 , join 결과 안나와요 > 

--사원테이블에서 사원들의 평균월급보다 더 많은 월급을 받는 사원의 사번 , 이름 , 급여 출력

/
select *
from emp
where avg(sal) 
*/

select avg(sal) from emp; --2073

select empno , ename , sal
from emp
where sal > 2073;

-------------------------------------------------
select empno , ename , sal
from emp
where sal > (select sal from emp);




--종류
--1. single row subquery : subquery 실행 결과가 1개의 row(단일값) : 한개의 값

--2. Multi row subquery : subquery 실행 결과가 여러개의 row(컬럼 하나)
--select sal from emp;

--구분하는 이유 (사용되는 연산자 차이)
--연산자(in , not in) 추가적으로 (all , any)
--ALL : sal > 1000 and sal > 2000 and ....
--ANY : sal > 1000 or sal > 2000 or ....

--subquery 만드는 문법
--1. subquery 는 괄호안에 있어야 한다 > (select comm from ...)
--2. subquery 는 단일 컬럼으로 구성 > (select empno , ename from )( x )
--                                  (select ename from ...) (0)

--subquery 가 있는 문장
--1. subquery 실행
--2. subquery 의 결과값을 가지고 main 쿼리가 실행 된다
--3. subquery 는 단독으로 실행 가능한 쿼리여야 한다

--사원테이블에서 jones의 급여보다 더 많은 급여를 받는 사원의 사번 , 이름 , 급여를 출력

select sal from emp where ename ='JONES'; --2975

select empno , ename, sal
from emp
where sal > (select sal from emp where ename ='JONES');

select *
from emp
where sal in (select sal from emp where sal > 2000);
--sal = 2975 or sal = 2850 or sal= 2450 or sal =3000 or sal =5000;

select *
from emp
where sal not in (select sal from emp where sal > 2000);
--sal != 2975 and sal != 2850 and sal != 2450 and sal !=3000 and sal !=5000;

--부하직원이 있는 사원의 사번과 이름을 출력하세요
select mgr from emp;


--부하직원이 없는 사원의 사번과 이름을 출력하세요


select * from emp 
where empno not in (select mgr from emp); 






--empno=7902 or empno=null or ...

--부하직원이 없는 사원의 사번과 이름을 출력하세요
select * from emp 
where empno not in (select nvl(mgr,0) from emp); 
--empno!=7902 and empno!=null and ...  (and 조건이 null 있으면 결과는 null)

--king 에게 보고하는  즉 직속상관이 king인 사원의 사번 , 이름 , 직종 , 관리자 사번
--을 출력하세요
select empno from emp where ename='KING'; 7839

select * from emp
where mgr = (select empno from emp where ename='KING');

--20번 부서의 사원중에서 가장 많은 급여를 받는 사원보다 더 많은 급여를 받는 
--사원의 사번 , 이름 , 급여 , 부서번호 출력해보세요

select max(sal) from emp where deptno=20; --3000

select empno ,ename , sal , deptno
from emp
where sal > (select max(sal) from emp where deptno=20);

--subquery 집계함수 사용빈도가 ..... 
--직종이 salesman 인 사원과 같은 부서에서 근무하고
--직종이 salesman 인 사원과 같은 월급을 받는 사원의 모든 정보를 출력하세요

select deptno from emp where job ='SALESMAN'; --mulit row

select sal from emp where job='SALESMAN'; --multi row

select *
from emp
where deptno in (select deptno from emp where job ='SALESMAN')
      and sal in (select sal from emp where job='SALESMAN');

--QUIZ) 경품 (추후공지) : 25분까지
--중급
--자기 부서의 평균 월급보다 더 많은 월급을 받는 사원의 사번 , 이름 , 부서번호 , 
--부서별 평균 월급을 출력하세요

--hint) select deptno , avg(sal) from emp group by deptno;
--만약 이결과를 담고있는 가상의 테이블이 존재한다면 ....

--hint) from 절에도 서브쿼리 사용가능
-- (in-line view) > 개발자 가지는 마지막 방법 (가상테이블)
select e.empno, e.ename , e.deptno , e.sal ,trunc(s.avgsal,0)
from emp e join (select deptno, avg(sal) as avgsal from emp group by deptno) s
on e.deptno = s.deptno
where e.sal > s.avgsal;

-------------------------------------------------------------------------------
--1. 'SMITH'보다 월급을 많이 받는 사원들의 이름과 월급을 출력하라.
SELECT ENAME, SAL
FROM EMP
WHERE SAL>(SELECT SAL
               FROM EMP
               WHERE ENAME='SMITH');
 
--2. 10번 부서의 사원들과 같은 월급을 받는 사원들의 이름, 월급,
-- 부서번호를 출력하라.
SELECT ENAME, SAL, DEPTNO
FROM EMP
WHERE SAL IN(SELECT SAL
                 FROM EMP
                 WHERE DEPTNO=10);
 
--3. 'BLAKE'와 같은 부서에 있는 사원들의 이름과 고용일을 뽑는데
-- 'BLAKE'는 빼고 출력하라.
SELECT ENAME, HIREDATE
FROM EMP
WHERE DEPTNO=(SELECT DEPTNO
                     FROM EMP
                     WHERE ENAME='BLAKE')
AND ENAME!='BLAKE';
 
--4. 평균급여보다 많은 급여를 받는 사원들의 사원번호, 이름, 월급을
-- 출력하되, 월급이 높은 사람 순으로 출력하라.
SELECT EMPNO, ENAME, SAL
FROM EMP
WHERE SAL>(SELECT  AVG(SAL)  FROM EMP)
ORDER BY SAL DESC;
 
--5. 이름에 'T'를 포함하고 있는 사원들과 같은 부서에서 근무하고
-- 있는 사원의 사원번호와 이름을 출력하라.
SELECT EMPNO, ENAME
FROM EMP
WHERE DEPTNO IN(SELECT DEPTNO
                       FROM EMP
                       WHERE ENAME LIKE '%T%');
--where deptno = 20 or deptno= 30

--6. 30번 부서에 있는 사원들 중에서 가장 많은 월급을 받는 사원보다
-- 많은 월급을 받는 사원들의 이름, 부서번호, 월급을 출력하라.
--(단, ALL(and) 또는 ANY(or) 연산자를 사용할 것)
SELECT ENAME, DEPTNO, SAL
FROM EMP
WHERE SAL > (SELECT MAX(SAL)
                FROM EMP
                WHERE DEPTNO=30);
 
SELECT ENAME, DEPTNO, SAL
FROM EMP
WHERE SAL > ALL(SELECT SAL
  FROM EMP
  WHERE DEPTNO=30)
 
--where sal > 1600 and sal > 1250 and sal > 2850 and sal > 1500 and sal > 950
 
 
--7. 'DALLAS'에서 근무하고 있는 사원과 같은 부서에서 일하는 사원의
-- 이름, 부서번호, 직업을 출력하라.
SELECT ENAME, DEPTNO, JOB
FROM EMP
WHERE DEPTNO IN(SELECT DEPTNO    -- = 이 맞는데  IN
                      FROM DEPT
                      WHERE LOC='DALLAS');
 
--8. SALES 부서에서 일하는 사원들의 부서번호, 이름, 직업을 출력하라.
SELECT DEPTNO, ENAME, JOB
FROM EMP
WHERE DEPTNO IN(SELECT DEPTNO
                      FROM DEPT
                      WHERE DNAME='SALES')
 
--9. 'KING'에게 보고하는 모든 사원의 이름과 급여를 출력하라
--king 이 사수인 사람 (mgr 데이터가 king 사번)
SELECT ENAME, SAL
FROM EMP
WHERE MGR=(SELECT EMPNO
                FROM EMP
                WHERE ENAME='KING');
 
--10. 자신의 급여가 평균 급여보다 많고, 이름에 'S'가 들어가는
-- 사원과 동일한 부서에서 근무하는 모든 사원의 사원번호, 이름,
-- 급여를 출력하라.
SELECT EMPNO, ENAME, SAL
FROM EMP
WHERE SAL > (SELECT AVG(SAL)
                FROM EMP)
AND DEPTNO IN(SELECT DEPTNO
                   FROM EMP
                   WHERE ENAME LIKE '%S%');
 
--select * from emp
--where  deptno in  (
--                      select deptno from emp where sal > (select avg(sal) from emp)
--                      and ename like '%S%'
--                   )
 
--11. 커미션을 받는 사원과 부서번호, 월급이 같은 사원의
-- 이름, 월급, 부서번호를 출력하라.
SELECT ENAME, SAL, DEPTNO
FROM EMP
WHERE DEPTNO IN(SELECT DEPTNO
                      FROM EMP
                      WHERE COMM IS NOT NULL)
AND SAL IN( SELECT SAL
               FROM EMP
               WHERE COMM IS NOT NULL);
 
--12. 30번 부서 사원들과 월급과 커미션이 같지 않은
-- 사원들의 이름, 월급, 커미션을 출력하라.
SELECT ENAME, SAL, COMM
FROM EMP
WHERE SAL NOT IN(SELECT SAL
                        FROM EMP
                        WHERE DEPTNO=30)
AND COMM NOT IN(SELECT NVL(COMM, 0)
                         FROM EMP
                         WHERE DEPTNO=30 and comm is not null);
 
--SELECT NVL(COMM, 0)
--FROM EMP
--WHERE DEPTNO=30 and comm is not null;
 
--SELECT COMM
--FROM EMP
--WHERE DEPTNO=30 and comm is not null;
 
---------------------------------------------------------------------
--여기까지 초급 개발자 SQL 기초 과정 ---------------------------------
--select 
--from
--where
--group by
--having
--order by

--함수 사용 
--JOIN
--SUBQUERY 까지
---------------------------------------------------------------------
--[INSERT , UPDATE , DELETE] 암기
/*
오라클 기준
DDL (데이터 정의어) : create , alter , drop , truncate (rename, modify)
DML (데이터 조작어) : insert , update , delete
DQL (데이터 질의어) : select
DCL (데이터 제어어) : 권한 (grant , revoke)
TCL (트랜잭션)      : commit , rollback , savepoint
*/

--DML 작업
--트랜잭션 : 하나의 논리적인 작업 단위 
--은행업무 (A계좌에 출금 ~ B계좌 이체) 하나의 작업
--작업단위 (성공 , 실패)
--commit , rollback (oracle) 

--Oracle 제공 system table 
select * from tab; --현재 접속한 계정(kosta) 다룰 수 있는 테이블 목록

desc emp; --컬럼이름 , null 여부 , 타입 정보 확인

select * from tab where tname='BOARD'; --테이블 생성 전에 확인

select * from col; --컬럼목록

select * from col where lower(tname) = 'emp'; --특정 테이블이 가지는 컬럼정보 확인

select * from user_tables; --테이블 관련 상세 정보

select * from user_tables where table_name = 'DEPT';
---------------------------------------------------------------------------
--DML (Oracle.pdf 168Page)
/*
INSERT INTO table_name [(column1[, column2, . . . . . ])]
VALUES  (value1[, value2, . . . . . . ]);
*/
create table temp(
  id number primary key , --id 컬럼에 null(x) , 중복 데이터(x) > 유일한(1건) 보장 : where id=100
  name varchar2(20) --null 허용
);

select * from temp;


--1. 가장 일반적인 insert
insert into temp(id,name) values(100,'홍길동');

select * from temp;
commit;

--2. 컬럼 리스트 생략 
insert into temp values(200,'김유신'); --모든 컬럼에 데이터 넣는 경우 (컬럼 리스트 생략 가능)

select * from temp;
commit;

--3. 특정 컬럼에 데이터 
--insert into temp values(100); --error
--insert into temp(id) values(100); -- 문법(0) pk 제약 위반
insert into temp(id) values(300);

select * from temp;
commit;

insert into temp(name) values('바보'); --문법 pk (null 허용 안해요)
-------------------------------------------------------------------------
--재미 ^^
--pl-sql 
create table temp2(id varchar2(20));

/*
BEGIN
  FOR i IN 1..1000 LOOP
    insert into temp2(id) values('A'|| to_char(i));
  END LOOP;
END;
*/
select * from temp2;
commit;
---------------------------------------------------------------
create table temp3(
 memberid number(3) not null,
 name nvarchar2(10), --default null 허용
 regdate date default sysdate -- 기본값 설정 (insert 하지 않으면 기본값)
);
select sysdate from dual;

insert into temp3(memberid, name, regdate)
values(100,'홍길동','2017-08-24');

select * from temp3;

insert into temp3(memberid, name)
values(200,'김유신');

select * from temp3;

insert into temp3(memberid)
values(300);

select* from temp3;

commit;
-------------------------------------------------------------------
--옵션 (TIP)
--1. 대량 데이터 insert 하기
create table temp4(id number);

create table temp5(num number);

insert into temp4(id) values(1);
insert into temp4(id) values(2);
insert into temp4(id) values(3);
insert into temp4(id) values(4);
insert into temp4(id) values(5);
insert into temp4(id) values(6);
insert into temp4(id) values(7);
insert into temp4(id) values(8);
insert into temp4(id) values(9);
insert into temp4(id) values(10);

commit;

select * from temp4;
--요구사항 : temp4 테이블에 있는 데이터를 temp5 넣고 싶어요
--insert into 테이블명(컬럼리스트) select 구문 (values 대신select 구문)

insert into temp5(num)
select id from temp4;


select * from temp5;

--단 insert 컬럼의 개수와 타입 동일

commit;

--2. Insert
--테이블이 없는 상황에서 [테이블 만들고] [데이터 삽입]
--단 제약 정보는 복사 되지 않아요
--테이블 구조를 복사 테이블 생성 -> 생성된 테이블에 데이터 삽입

create table copyemp
as
   select * from emp;

select * from copyemp;

create table copyemp2
as
    select empno ,ename, job ,sal from emp where deptno=20;

select * from copyemp2;

--단점
select * from user_constraints where table_name='EMP';
select * from user_constraints where table_name='COPYEMP2'; --not null 까지 복사 

create table pktest(id number primary key);
insert into pktest(id) values(100);
commit;

create table pktest2
as
   select * from pktest;

select * from pktest2;
select * from user_constraints where table_name='PKTEST';
select * from user_constraints where table_name='PKTEST2';
---------------------------------------------------------------------------
--Quiz
--Emp 테이블과 같은 구조의 Emp2라는 테이블을 만들고 싶어요
--단 데이터복사하지 않고 구조만 (틀) 만 복사하고 싶어요



create table emp2
as
  select * from emp where 1=2;




select * from emp2;

insert into emp2
select * from emp where sal> 2000;


select * from emp2;
commit;

----------------------------------[INSERT END]--------------------------
--[UPDATE]
/*
UPDATE    table_name
SET    column1 = value1 [,column2 = value2, . . . . . . .]
[WHERE    condition];

*/

select * from copyemp;

update copyemp
set sal =0;

select* from copyemp;
commit;

update copyemp
set job ='NOT'
where deptno =20;

select * from copyemp order by deptno;
commit;

--point (subquery => update 구문하고 궁합)
update copyemp
set sal = (select sum(sal) from emp);

select * from copyemp;
commit;

update copyemp
set ename='AAAA' , job='BBBB' , hiredate=sysdate
where deptno=10;


select * from copyemp where deptno=10;

-------------------------[update END]---------------------------------
--[DELETE]

delete from copyemp;
select* from copyemp;

rollback;

delete from copyemp where deptno=20; 
select* from copyemp;

commit;

--------------------------[delete END] ---------------------------------

--APP(JAVA)   ->  DB서버 
--CRUD 작업 
--Create : Insert (대량 작업)
--Read  : Select (전체 조회 , 조건 조회(1건 row )) : 
--Update : update
--Delete : delete
--DML(insert , delete , update) : transaction (commit , rollback)

-- 전체조회 , 조건조회 , 삽입 , 삭제 , 수정 ..... 개발자 ....
-------------------------------------------------------------------------
--[ DDL  ] create , alter , drop
select * from user_tables where lower(table_name) = 'board';

drop table board;

--alter session set nls_date_format='YYYY-MM-DD HH24:MI:SS';
create table board(
  boardid number,
  title varchar2(50),
  content varchar2(2000),
  regdate date
);

desc board;

select * from user_tables where lower(table_name) = 'board';
select * from user_constraints where lower(table_name) = 'board';

--Oracle 11g 가상컬럼(조합 컬럼)
create table vtable(
  no1 number,
  no2 number,
  no3 number GENERATED always as (no1 + no2) VIRTUAL
);
--학생 테이블
--국어 , 영어 , 수학 , 총점 , 평균
insert into vtable (no1 ,no2) values(100,200);

select * from vtable;

--no3  데이터를 직접 넣을 수 있을까요 : virtual column 데이터 직접(x)
--insert into vtable(no1, no2 , no3) values(200,300,500);


--Tip
select column_name , data_type, data_default
from user_tab_columns where table_name='VTABLE';

commit;

--참고 (현업에서 사용되는 가상컬럼)
--제품 : 분기별 (4분기) > 입고일에 따라서 1분기 , 3분기 자동 insert 
create table vtable2(
no number,
p_code char(4), --제품코드 A001
p_date char(8), --입고일 20170808
p_qty  number, --수량
p_bungi number(1) -- 4분기 가상컬럼
       GENERATED always as (
            CASE WHEN substr(p_date,5,2) IN ('01','02','03') THEN 1
                  WHEN substr(p_date,5,2) IN ('04','05','06') THEN 2
                  WHEN substr(p_date,5,2) IN ('07','08','09') THEN 3
                  ELSE 4
            END      
       ) virtual

);

select column_name , data_type, data_default
from user_tab_columns where table_name='VTABLE2';


insert into vtable2(p_date) values('20170102');
insert into vtable2(p_date) values('20170202');
insert into vtable2(p_date) values('20170730');
insert into vtable2(p_date) values('20171202');
commit;

select * from vtable2;

-----------------------------------------------------------------
--1. 테이블 생성하기
create table temp6(id number);

--2. 테이블 생성했는데 컬럼 추가하기
--  기존 테이블에 컬럼 추가하기
alter table temp6
add ename varchar2(20);

desc temp6;

--3. 기존테이블에 컬럼의 이름 잘못표기 (ename -> username)
--  기존테이블에  있는 기존 컬럼명 바꾸기
alter table temp6
rename column ename to username;

desc temp6;

--4. 기존 테이블에 있는 기존 컬럼의 Type 수정
--modify
alter table temp6
modify (username varchar2(200));

desc temp6;

--5. 기존 테이블 있는 컬럼 삭제
alter table temp6
drop column username;

desc temp6;

select * from temp6;

delete from temp6; --데이터 삭제
--초기 크기 temp6(1M) -> 10만건 -> 100M -> delete 10만건 >  100M

--truncate ( 조건절 사용 (x))
--초기 크기 temp6(1M) -> 10만건 -> 100M -> truncate 10만건 >  1M

drop table temp6; 
-------------------------------------------------------------------
--Tip
--출근 : select ... 
--insert , delete , update 작업 (DML) -> 작업 (commit ,rollback) 문제 
--DML -> Log 파일 > Log 파일 기록 > DML 수행되기전 log write 먼저 수행
--의심 : log 파일 (full) > log 백업 > log 삭제 

--------------------------------------------------------------------
--[테이블 제약 설정하기]
--Oracle.pdf (page 144)
--데이터베이스 : 무결성 
--제약(constraint) : 무결성 강제 보장 (Table ...)

--제약(insert ,update) ..적용

--오라클 제약 정보

--1, not null : null값을 입력하지 못하게 하는 제약  (ms-sql : 옵션)
--2. unique  : 중복값을 입력 못하게 하는 제약 (null 은 고려하지 않는다) >not null 추가 ...
--3. primary key : not null + unique > 열쇠 > board where boardid =100; 1건(1row) 보장
--  자동 index설정
--  테이블 1개 (묶어서 1개) ( id , jumin) 묶어서 1개 가능
--4. foreign key (참조제약) : 테이블과 테이블간의 관계 설정 
--5. check : 설정한 값만 입력을 받게 하는 제약(gender : 남 ,여) 입력 (where 절)
--                                          where gender in('남', '여')

--제약 생성 시점
--1. 테이블 생성시 (create table...)
--2. 테이블 생성이후 추가적으로 (alter table ...add )

select * from user_constraints where table_name='EMP';

--[제약 생성하기]

create table temp7(
  id number constraint pk_temp7_id primary key,
  --약식 id number primary key  단점 : 제약 이름 자동 설정 : SYS_C006997
  name varchar2(20) not null,
  addr varchar2(50)
);
select * from user_constraints where table_name='TEMP7';

insert into temp7 values(100,'홍길동','서울시 강남구');

select * from temp7;

insert into temp7 values(100,'홍길동','서울시 강남구'); --unique constraint (KOSTA.PK_TEMP7_ID) violated

insert into temp7(id) values(200); --cannot insert NULL into ("KOSTA"."TEMP7"."NAME")

insert into temp7(id,name) values(200,'홍길동'); --OK

select * from temp7;


commit;

------------------------------------------------------------------------------
create table temp8(
 id number constraint pk_temp8_id primary key, --pk는 테이블 당 1개 (묶어서 1개)
 name varchar2(20) not null,
 jumin char(6) constraint uk_temp8_jumin unique, --null 허용 안될까 
 --jumin char(6) not null constraint uk_temp8_jumin unique, --not null , unique
 addr varchar2(20)
);
select * from user_constraints where table_name='TEMP8';

insert into temp8(id,name,jumin,addr)
values(100,'김유신','123456','경기도');

select * from temp8;

insert into temp8(id,name,addr)
values(200,'홍길동','경기도');

insert into temp8(id,name,addr)  --unique > null 에 대한 중복 체크 안해요
values(300,'아무개','경기도');

select * from temp8;

---------------------------------------------------------------------------
--제약 : 테이블 생성 이후 제약 추가
create table temp9 (id number);

--1. 기존 테이블에 제약 추가하기
--기존 데이터가 중복값이 있으면 > 제약 추가 안되요
alter table temp9
add constraint pk_temp9_id primary key(id);

select * from user_constraints where table_name='TEMP9';


select * from temp9;

alter table temp9
add ename varchar2(20);

select * from temp9;

desc temp9;
--ename 컬럼에 not null
--문법이 없어요
--alter table temp9
--add constraint .... not null(ename)

--not null 추가(modify)
alter table temp9
modify (ename not null);

desc temp9;
------------------------------------------------------------------
--[check]
create table temp10(
 id number constraint pk_temp10_id primary key, --pk는 테이블 당 1개 (묶어서 1개)
 name varchar2(20) not null,
 jumin char(6) constraint uk_temp10_jumin unique, --null 허용 안될까 
 addr varchar2(20),
 age number constraint ck_temp10_age check(age >= 19)     --where age >= 19
                                                         --where gender in('남','여')     
);

select * from user_constraints where table_name='TEMP10';

insert into temp10 values(100,'홍길동','123456','서울시 강남구',10); --check constraint (KOSTA.CK_TEMP10_AGE) violated

insert into temp10 values(100,'홍길동','123456','서울시 강남구',19);


select * from temp10;

commit;
-----------------------------------------------------------------------------
--[참조 제약] RDBMS (테이블과 테이블 관계) > 무결성 확보 
create table c_emp
as
  select empno, ename, deptno from emp where 1=2;
  
  
create table c_dept
as
  select deptno , dname from dept where 1=2;
  
select * from c_emp;
select * from c_dept;

--1. c_dept (deptno) 참조 -> c_emp(deptno) 참조하고 싶어요 (참조하는 쪽 : foreign key)
--1. PK 제약(c_dept , deptno)
alter table c_dept
add constraint pk_c_dept_deptno primary key(deptno); --선행

alter table c_emp
add constraint fk_c_emp_deptno foreign key(deptno) references c_dept(deptno);


--참조 무결성

insert into c_dept(deptno, dname) values(100,'인사팀');
insert into c_dept(deptno, dname) values(200,'관리팀');
insert into c_dept(deptno, dname) values(300,'회계팀');
commit;

select * from c_dept;

--사원입사
--insert into c_emp(empno,ename,deptno)
--values(1000,'홍길동',10);  10번 부서는 c_dept 존재하지 않아요

--사원입사
insert into c_emp(empno,ename,deptno) values(1000,'홍길동',100); 

insert into c_emp(empno,ename,deptno) values(2000,'김유신',null);  --not null

select * from c_emp;

delete from c_dept where deptno=100; --참조가 되고 있는 경우 삭제 (x)
delete from c_dept where deptno=200; --참조가 안되고 있는 경우 삭제 (0)

commit;
--POINT (테이블 설계시 고려사항)
--c_dept (deptno not null fk) : 모든 사원은 입사시 부서를 가져야 한다
--c_dept (deptno fk) : 사원은 부서를 안 가질 수도 있어

/* page 145
column datatype [CONSTRAINT constraint_name]
REFERENCES table_ name (column1[,column2,..] [ON DELETE CASCADE])
column datatype,
. . . . . . . ,
[CONSTRAINT constraint_name] FOREIGN KEY (column1[,column2,..])
REFERENCES table_name (column1[,column2,..] [ON DELETE CASCADE])
*/

create table t1
(
  col1 number, --constraint pk_t1_col1 primary key,
  col2 varchar2(20),
  constraint pk_t1_col1 primary key(col1)
  --constraint pk_t1_col1 primary key(col1,col2) --중복키
);

create table t2(
  col1 number,
  col2 varchar2(20),
  
 constraint fk_t2_col2 foreign key(col1) references t1(col1) on delete cascade
);

insert into t1 values(1,'A');
insert into t1 values(2,'B');
insert into t1 values(3,'C');
commit;

insert into t2 values(1,'AAA');
insert into t2 values(3,'CCC');
commit;


select * from t1;
select * from t2;

delete from t1 where col1=1;

commit;

--------------------------------제약 END---------------------------------------
--학생 성적 테이블
--학번의 데이터는 중복되거나 NULL 값을 허용하면 안된다
--이름 NULL 값을 허용하지 않는다
--국어
--영어
--수학 점수 컬럼은 숫자 타입이고 NULL 값을 허용
--는 값을 입력하지 않으면  default로 0값을 갖는다
--총점 ,평균 컬럼은 가상컬럼으로(조합컬럼) 생성한다
--학과코드는 학과 테이블에 학과코드를 참조한다
--학번 , 이름 , 국어 , 영어 , 수학 , 총점 , 평균 , 학과코드

--학과 테이블
--학과코드 데이터는 중복되거나 NULL 값을 허용하면 안된다,
--학과명 은 null값을 허락하지 않는다

--학과코드 , 학과명

--그리고 select 결과는
--학번 , 이름  총점, 평균 , 학과코드 , 학과명 을 출력하세요


---------------------------------------------------------------------
--1> 부서테이블의 모든 데이터를 출력하라.
 
 
--2> EMP테이블에서 각 사원의 직업, 사원번호, 이름, 입사일을 출력하라.
 
--3> EMP테이블에서 직업을 출력하되, 각 항목(ROW)가 중복되지 않게
-- 출력하라.
 
 
--4> 급여가 2850 이상인 사원의 이름 및 급여를 출력하라.
 
 
--5> 사원번호가 7566인 사원의 이름 및 부서번호를 출력하라.
 
 
--6> 급여가 1500이상 ~ 2850이하의 범위에 속하지 않는 모든 사원의 이름
-- 및 급여를 출력하라.
 
 
--7> 1981년 2월 20일 ~ 1981년 5월 1일에 입사한 사원의 이름,직업 및 
--입사일을 출력하라. 입사일을 기준으로 해서 오름차순으로 정렬하라.
 
 
--8> 10번 및 30번 부서에 속하는 모든 사원의 이름과 부서 번호를
-- 출력하되, 이름을 알파벳순으로 정렬하여 출력하라.
 
--9> 10번 및 30번 부서에 속하는 모든 사원 중 급여가 1500을 넘는
-- 사원의 이름 및 급여를 출력하라.
--(단 컬럼명을 각각 employee 및 Monthly Salary로 지정하시오)
 
--10> 관리자가 없는 모든 사원의 이름 및 직위를 출력하라.
 
 
--11> 커미션을 받는 모든 사원의 이름, 급여 및 커미션을 출력하되, 
-- 급여를 기준으로 내림차순으로 정렬하여 출력하라.
 
 
--12> 이름의 세 번째 문자가 A인 모든 사원의 이름을 출력하라.
 
--13> 이름에 L이 두 번 들어가며 부서 30에 속해있는 사원의 이름을 
--출력하라.
 
 
--14> 직업이 Clerk 또는 Analyst 이면서 급여가 1000,3000,5000 이 
-- 아닌 모든 사원의 이름, 직업 및 급여를 출력하라.
 
--15> 사원번호, 이름, 급여 그리고 15%인상된 급여를 정수로 표시하되 
--컬럼명을 New Salary로 지정하여 출력하라.
 
 
--16> 15번 문제와 동일한 데이타에서 급여 인상분(새 급여에서 이전 
-- 급여를 뺀 값)을 추가해서 출력하라.(컬럼명은 Increase로 하라). 
 
 
 
--18> 모든 사원의 이름(첫 글자는 
-- 대문자로, 나머지 글자는 소문자로 표시) 및 이름 길이를 표시하는
-- 쿼리를 작성하고 컬럼 별칭은 적당히 넣어서 출력하라.
 
 
--19> 사원의 이름과 커미션을 출력하되, 커미션이 책정되지 않은 
-- 사원의 커미션은 'no commission'으로 출력하라.
 
 
--20> 모든 사원의 이름,부서번호,부서이름을 표시하는 질의를 작성하라.
 
 
--21> 30번 부서에 속한 사원의 이름과 부서번호 그리고 부서이름을 출력하라.
 
 
--22> 30번 부서에 속한 사원들의 모든 직업과 부서위치를 출력하라.
--(단, 직업 목록이 중복되지 않게 하라.)
 
 
--23> 커미션이 책정되어 있는 모든 사원의 이름, 부서이름 및 위치를 출력하라.
 
 
--24> 이름에 A가 들어가는 모든 사원의 이름과 부서 이름을 출력하라.
 
 
--25> Dallas에서 근무하는 모든 사원의 이름, 직업, 부서번호 및 부서이름을 
-- 출력하라.
 
 
--26> 사원이름 및 사원번호, 해당 관리자이름 및 관리자 번호를 출력하되,
-- 각 컬럼명을 employee,emp#,manager,mgr#으로 표시하여 출력하라.
 
--27> 모든 사원의 이름,직업,부서이름,급여 및 등급을 출력하라.
 
 
--28> Smith보다 늦게 입사한 사원의 이름 및 입사일을 출력하라.
 
--29> 자신의 관리자보다 먼저 입사한 모든 사원의 이름, 입사일, 
-- 관리자의 이름, 관리자의 입사일을 출력하되 각각 컬럼명을 
-- Employee,EmpHiredate, Manager,MgrHiredate로 표시하여 
-- 출력하라.
 
 
--30> 모든 사원의 급여 최고액,최저액,총액 및 평균액을 출력하되 
-- 각 컬럼명을 Maximum,Minimum,Sum,Average로 지정하여 출력하라.
 
--31> 각 직업별로 급여 최저액.최고액,총액 및 평균액을 출력하라.
 
--32> 직업이 동일한 사람 수를 직업과 같이 출력하라.
 
--33> 관리자의 수를 출력하되, 관리자 번호가 중복되지 않게하라.
-- 그리고, 컬럼명을 Number of Manager로 지정하여 출력하라.
 
 
--34> 최고 급여와 최저 급여의 차액을 출력하라.
 
--35> 관리자 번호 및 해당 관리자에 속한 사원들의 최저 급여를 출력하라.
-- 단, 관리자가 없는 사원 및 최저 급여가 1000 미만인 그룹은 제외시키고 
-- 급여를 기준으로 출력 결과를 내림차순으로 정렬하라.
 
 
--36> 부서별로 부서이름, 부서위치, 사원 수 및 평균 급여를 출력하라.
-- 그리고 각각의 컬럼명을 부서명,위치,사원의 수,평균급여로 표시하라.
 
 
--37> Smith와 동일한 부서에 속한 모든 사원의 이름 및 입사일을 출력하라.
-- 단, Smith는 제외하고 출력하시오
 
 
--38> 자신의 급여가 평균 급여보다 많은 모든 사원의 사원 번호, 이름, 급여를 
--    표시하는 질의를 작성하고 급여를 기준으로 결과를 내림차순으로 정렬하라.
 
 
--39> 이름에 T가 들어가는 사원의 속한 부서에서 근무하는 모든 사원의 사원번호
-- 및 이름을 출력하라.
 
 
--40> 부서위치가 Dallas인 모든 사원의 이름,부서번호 및 직위를 출력하라.
 
 
--41> KING에게 보고하는 모든 사원의 이름과 급여를 출력하라.
 
 
--42> Sales 부서의 모든 사원에 대한 부서번호, 이름 및 직위를 출력하라.
 
 
--43> 자신의 급여가 평균 급여보다 많고 이름에 T가 들어가는 사원과 동일한
-- 부서에 근무하는 모든 사원의 사원 번호, 이름 및 급여를 출력하라.
 
 
--44> 커미션을 받는 사원과 급여가 일치하는 사원의 이름,부서번호,급여를 
-- 출력하라.
 
 
--45> Dallas에서 근무하는 사원과 직업이 일치하는 사원의 이름,부서이름,
--     및 급여를 출력하시오
 
 
--46> Scott과 동일한 급여 및 커미션을 받는 모든 사원의 이름, 입사일 및 
-- 급여를 출력하시오
 
 
--47> 직업이 Clerk 인 사원들보다 더 많은 급여를 받는 사원의 사원번호,
-- 이름, 급여를 출력하되, 결과를 급여가 높은 순으로 정렬하라.
 
  
--48> 이름에 A가 들어가는 사원과 같은 직업을 가진 사원의 이름과
-- 월급, 부서번호를 출력하라.
 
 
--49> New  York 에서 근무하는 사원과 급여 및 커미션이 같은 사원의 
-- 사원이름과 부서명을 출력하라.
 
 
 
--50> Dallas에서 근무하는 사원과 직업 및 관리자가 같은 사원의 사원번호,사원이름,
--    직업,월급,부서명,커미션을 출력하되 커미션이 책정되지 않은 사원은 NoCommission
--    으로 표시하고, 커미션의 컬럼명은 Comm으로 나오게 출력하시오.
--    단, 최고월급부터 출력되게 하시오


-------------------------------------------------------------------------------
--[VIEW ]
--alter session set nls_date_format='YYYY-MM-DD HH24:MI:SS';
--가상테이블 
--객체 (create 구문 사용)
--생성 : create view 뷰이름  as view가 보는 목록(select 구문)
--view 는 테이블 처럼 사용되지만 실제 물리적인 테이블은 아니다
--메모리상에 만들어지는 가상 테이블 (subquery  -> in line view ) from ( select )
--view 는 sql 문장 덩어리 

--Oracle.pdf(Page 192)

--2. View 가상 테이블 
--사용법 : 일반 테이블과 동일하게 from 절에서
--DML(insert , update ,delete) 가능 -> view 통해서 DML 가능(View 볼수 있는 데이터)


--3. View 사용
-- 개발자 편리성 .....(join , subquery)통해서 쉽게 데이터 처리 (집계함수)
-- 복잡한 쿼리 (미리 view 생성) 
-- 보안 적인 측면 (신입 사원에게 특정 데이터만 노출)


create view v_001
as
  select empno ,ename from emp;

select * from v_001;
select * from v_001 where empno=7788;

create view v_002
as
  select e.empno , e.ename , e.sal , e.deptno , d.dname
  from emp e join dept d
  on e.deptno = d.deptno;

select* from v_002 where deptno=20;

create view v_003
as
  select deptno , avg(sal) as avgsal
  from emp
  group by deptno;

select  * from v_003;

--view 객체를 만들어서 사용
select e.empno, e.ename , e.deptno , e.sal ,trunc(s.avgsal,0)
from emp e join v_003 s
on e.deptno = s.deptno
where e.sal > s.avgsal;


/*
CREATE  [OR REPLACE] [FORCE | NOFORCE]  VIEW view_name [(alias[,alias,...])]
AS Subquery 
[WITH CHECK OPTION  [CONSTRAINT  constraint ]]
[WITH READ ONLY]

OR REPLACE    이미 존재한다면 다시 생성한다.
FORCE        Base Table 유무에 관계없이 VIEW을 만든다.
NOFORCE    기본 테이블이 존재할 경우에만 VIEW를 생성한다.
view_name    VIEW의 이름
Alias     Subquery를 통해 선택된 값에 대한 Column명이 된다.
Subquery    SELECT문장을 기술한다.
WITH CHECK OPTION  VIEW에 의해 액세스 될 수 있는 행만이 입력,갱신될 수 있다. 
Constraint    CHECK OPTON제약 조건에 대해 지정된 이름이다.
WITH READ ONLY   이VIEW에서 DML이 수행될 수 없게 한다.
*/

--1. create or replace v_007 as (수정 overwrite)

--2. view 도 가상테이블 (컬럼명)  (select sum(sal) as sumsal , avg(sal) as avgsal from emp view로)

create or replace view v_emp
as
  select empno , ename , deptno from emp where deptno=20;
  

select * from v_emp; 

select * from v_emp where deptno=10; --볼 수 없다 ...


--VIEW 를 통한 DML 가능(insert , update ,delete )작업 가능
--단 view를 통해서 볼수 있는 데이터
--DML (단일 테이블 만) 가능 > join , union , 로 구성된 view 는 DML작업 안됨

select * from v_emp;

delete from v_emp where deptno=30; --적용안됨

delete from v_emp;

select * from emp;

rollback;

--1. 30번 부서 사원들의 직위(종), 이름, 월급을 담는 VIEW를 만들어라.
CREATE OR REPLACE  VIEW VIEW100
AS
  SELECT JOB, ENAME, SAL
  FROM EMP
  WHERE DEPTNO=30;
 
SELECT * FROM VIEW100;
 
 
 
--2. 30번 부서 사원들의  직위, 이름, 월급을 담는 VIEW를 만드는데,
-- 각각의 컬럼명을 직위, 사원이름, 월급으로 ALIAS를 주고 월급이
-- 300보다 많은 사원들만 추출하도록 하라.
 
CREATE OR REPLACE VIEW  VIEW101
( 직위, 사원이름 ,월급 )
AS
 SELECT JOB  , ENAME , SAL
 FROM EMP
 WHERE DEPTNO=30 AND SAL > 300;
 
SELECT * FROM VIEW101
 
--3. 부서별 최대월급, 최소월급, 평균월급을 담는 VIEW를 만들어라.
CREATE OR REPLACE VIEW  VIEW102
AS
 SELECT DEPTNO, MAX(SAL) AS "최대월급",
  MIN(SAL) AS "최소월급",
  AVG(SAL) AS "평균월급"
 FROM EMP
 GROUP BY DEPTNO
 
 
SELECT * FROM VIEW102
       
--4. 부서별 평균월급을 담는 VIEW를 만들되, 평균월급이 2000 이상인
-- 부서만 출력하도록 하라.
--from 조건 => where
--group by 조건 => having
 
CREATE OR REPLACE VIEW VIEW103
AS
 SELECT DEPTNO, AVG(SAL) AS "평균월급"
 FROM EMP
 GROUP BY DEPTNO
 HAVING AVG(SAL) >=2000
 
----------------------------------------
SELECT v.deptno,v.평균월급 , d.dname
FROM view103 v JOIN dept d
ON v.deptno = d.deptno
-----------------------------------------
 
--5. 직종별 총월급을 담는 VIEW를 만들되, 직위가 MANAGER인
-- 사원들은 제외하고 총월급이 3000이상인 직위만 출력하도록 하라.
 
CREATE OR REPLACE VIEW VIEW104
AS
 SELECT JOB, SUM(SAL) AS "총월급"
 FROM EMP
 WHERE JOB!='MANAGER'
 GROUP BY JOB
 HAVING SUM(SAL)>=3000
 
SELECT * FROM VIEW104

------------------------------------------------------------------------------
--시퀀스 객체 (Oracle.pdf 185)
--[순번추출] [채번기]
--자동 번호를 생성하는 객체

/*
CREATE SEQUENCE  sequence_name
[INCREMENT BY  n]
[START WITH  n]
[{MAXVALUE n | NOMAXVALUE}]
[{MINVALUE n | NOMINVALUE}]
[{CYCLE | NOCYCLE}]
[{CACHE | NOCACHE}];

sequence_name    SEQUENCE의 이름입니다.
INCREMENT BY n  정수 값인 n으로 SEQUENCE번호 사이의 간격을 지정.
이 절이 생략되면 SEQUENCE는 1씩 증가.
START WITH n   생성하기 위해 첫번째 SEQUENCE를 지정.
이 절이 생략되면 SEQUENCE는 1로 시작.
MAXVALUE n    SEQUENCE를 생성할 수 있는 최대 값을 지정.
NOMAXVALUE     오름차순용 10^27 최대값과 내림차순용-1의 최소값을 지정.
MINVALUE n    최소 SEQUENCE값을 지정.
NOMINVALUE    오름차순용 1과 내림차순용-(10^26)의 최소값을 지정.
CYCLE | NOCYCLE  최대 또는 최소값에 도달한 후에 계속 값을 생성할 지의 여부를
지정. NOCYCLE이 디폴트.
CACHE | NOCACHE   얼마나 많은 값이 메모리에 오라클 서버가 미리 할당하고 유지
하는가를 지정. 디폴트로 오라클 서버는 20을 CACHE
*/

--게시판
--create table board(boardnum number primary key , title varchar2(20), ......)
--boardnum (not null , unique) 데이터
--where boardnum =100 > 하나의 row return 보장


--게시글 write(insert)
--insert into board(boardnum, title) values(1 , '처음 입니다');

--1 , 2 , 3 , .......
--문제) 처음 글은 1이고 그 이후 +1 증가된 고유한 값을 갖도록 쿼리 문을 만들고 싶어요
create table kboard(boardnum number primary key , title varchar2(50));

--insert into kboard(boardnum , title) values( ,?)

--처음글
insert into kboard(boardnum, title)
values((select count(*) +1 from kboard) , '처음');
--다음글
insert into kboard(boardnum, title)
values((select count(*) +1 from kboard) , '두번째');


commit;

select * from kboard;
--문제점 : (DML)
delete from kboard where boardnum=1;

select * from kboard;

insert into kboard(boardnum, title)
values((select count(*) +1 from kboard) , '세번째');
--중복값이 발생 ... PK 위반
--delete 하고 새로운 insert 문제 
----------------------------------------------------------
delete from kboard;
commit;

insert into kboard(boardnum, title)
values((select nvl(max(boardnum),0) +1 from kboard) , '첫번째');

select * from kboard;

insert into kboard(boardnum, title)
values((select nvl(max(boardnum),0) +1 from kboard) , '두번째');


delete from kboard where boardnum=1;

select * from kboard;

insert into kboard(boardnum, title)
values((select nvl(max(boardnum),0) +1 from kboard) , '세번째');

commit;

------------------------------------------------
--위 쿼리는 순번(채번)을 하는 별도의 [쿼리 (subquery)] 사용 ...
-------------------------------------------------
create sequence board_num;

--정보
select * from user_sequences;

/*
SEQUENCE 사용법
테이블에 사용할 절차적인 번호를 생성하기 위해 SEQUENCE 를 사용할 수 있다. NEXTVALUE 
와 CURRVALUE 의사열을 사용하여 SEQUENCE값을 참조한다.

1.4.1 NEXTVAL과 CURRVAL 의사열
가) 특징
1)  NEXTVAL는 다음 사용 가능한 SEQUENCE 값을 반환 한다. 
2)  SEQUENCE가 참조될 때 마다, 다른 사용자에게 조차도 유일한 값을 반환한다.
3)  CURRVAL은 현재 SEQUENCE값을 얻는다.
4)  CURRVAL이 참조되기 전에 NEXTVAL이 사용되어야 한다.

*/
select board_num.nextval from dual; --실 채번

select board_num.currval from dual; --채번 정보 확인

create table tboard(
 num number constraint pk_tboard_num primary key,
 title varchar2(20)
);

insert into tboard
values(board_num.nextval, '처음이예요');

select * from tboard;

rollback; --시퀀스 rollback대상이 아니다 

insert into tboard
values(board_num.nextval, '처음이예요2');

select * from tboard;

commit;

--sequence 하나만 생성 ( create sequence mynum)
--테이블 : 상품 게시판 , 후기 게시판 , 회원 게시판 
--모든 테이블에서 하나의 sequence  객체를 사용 
----------------------------------------------
--TIP)
--ms-sql 2012버전 이후 : 오라클처럼 sequence
--ms-sql 2012버전 이전 :
--(테이블 종속)
--ms-sql : create table board(boardnum int identity(1,1) , title varchar(20))
--insert into board(title) values('제목');

--my-sql
--create table board(boardnum int auto_increment , title varchar(20))
----insert into board(title) values('제목');
---------------------------------------------------------------------
--옵션

create sequence seq_num
start with 10
increment by 2;

select * from user_sequences;

select seq_num.nextval from dual;

select seq_num.currval  from dual;


--100건 insert --> sequence -> 100채번 -> 50건 삭제 -> insert  글번호 101번
--1.2,3,4,5,6,7 ...... 50.101번글 > 51건

--게시판 : (가장 최신글부터 보여 주세요)

--select * from board order by num desc
--101      --51 (화면에 보여질때)
--50       --50    
--49 ,,,,    --49  

--------------------------------------------------------------------------
--KEY POINT (sequence 와 rownum)
--의사컬럼 : 실제 물리적으로 존재하지 않는 컬럼

--ROWNUM : 실제로 테이블에 존재하지 않는 컬럼 (행 번호 부여)
--ROWID : 주소값 (행이 실제로 저장된 내주 주소값) -> 인덱스 등....

select rownum as "순번" , empno , ename from emp;

--Top-n 쿼리
--테이블에서 조건에 맞는 상위(TOP) 레코드에서 n개 추출

--ms-sql : select  top 10 --> select top 10,* from emp order by sal desc 

--Oracle : rownum (의사컬럼) -> select 한 결과에 번호를 붙이는 것

--급여를 많이 받는 상위 5명을 출력해라
--1단계
select e.*
from
(
  select *
  from emp order by sal desc
) e;


--2단계

select rownum, e.*
from
(
  select *
  from emp order by sal desc
) e
where rownum <=5;

--급여를 적게 받는 상위 10명을 추출해라
select rownum , e.empno, e.ename, e.sal
from (
      select * from emp order by sal asc
     ) e
where rownum <= 10; 
------------------------------------------------------------
--게시판 (페이징 처리 원리)
--100건 데이터 (row)

--총 100건
--pagesize =10 (한 페이지에 볼 수 있는 데이터 건수 10 row)
--건수 / pagesize > page개수
--pagecount = 10개의 페이지

--1~100
--1~10 (1Page)
--21~20 (2Page)
--91~100(10Page)
--게시판 pageing view
--[1][2][3][4][5][6][7][8][9][10]  (for ... 1~10 화면에 출력)
--[1] 번 페이지 클리 하면 (1~10)
--[10] 번 (91~100) select 해서 java 로 가지고 와서 화면에 출력

--pagelist (list 크기 3) ->java 코드 제어문 사용해서 
--[1][2][3][다음]
--[이전][4][5][6][다음]
--[이전][7][8][9][다음]
--[이전][10]



------------------------------------------------
--HR 계정 넘어가서 (107건)
select * from employees;

select s.num , s.employee_id, s.last_name
from(
      select rownum num , e.*
      from(
            select * from employees order by employee_id asc
          ) e
      where rownum <= 50    
     ) s where num >= 40;



select s.num , s.employee_id, s.last_name
from(
      select rownum num , e.*
      from(
            select * from employees order by employee_id asc
          ) e
      where rownum <= 10    
     ) s where num >= 1;
--또는 between A and B  > where rownum between 10 and 20

--JSP 에서 게시판 작성시 사용하는 쿼리 입니다 TODAY POINT ........,

