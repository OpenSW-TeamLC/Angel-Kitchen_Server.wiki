프로젝트 개요
===
오픈SW 개발자대회 참가 작품인 **Angel-Kitchen** 어플리케이션의 백엔드 파트 개발 일지
- - -

프로젝트 구조
===
![back](https://user-images.githubusercontent.com/33346331/130206438-fb17356b-7bd7-419c-bf86-4e67d6ed2680.jpg)
- - -

개발 내용
===
## 서버 인프라 구축
### 1. Heroku 앱 생성 및 애드온 패치
    $ heroku create 'appName'
    $ heroku addons:create jawsdb:kitefin
    $ heroku addons:create scheduler:standard
> mysql 애드온

> 스케줄러 애드온    

혹은 브라우저 대쉬보드를 통해 생성 및 패치 가능
### 2. 저장소 연동 및 빌드팩 추가
Git, Github, Container 방식 중

Github를 통해 해당 저장소를 연동

연동 후 *Automatic deploys* 를 사용해 해당 저장소에 commit 이벤트 발생 시 Heroku 앱 역시 자동으로 빌드 작업이 이루어지게 설정

또한, 환경설정을 통해 빌드팩을 NodeJS로 추가 ~~근데 첫 빌드 시 자동으로 저장소 해당 언어로 빌드팩을 잡아두는거 같긴하다~~

### 3. Dyno awake 작업
Heroku 앱은 기본적으로 30분 이상 실행되지 않으면 sleep 모드로 전환되어 자원 낭비를 방지하는 시스템으로 되어 있는데

요청&응답 작업이 주 내용인 본 Heroku 앱은 반응속도가 생명 이기에

*Kaffeine* 라는 오픈소스 앱을 이용해 30분 간격으로 핑을 날려 해당 문제를 해결 ~~그 외에도 직접 curl 작업을 작성하는 등 다양한 방식이 존재한다~~

#### 3.1 Dyno 사용 범위를 항상 체크해야
    $ heroku ps
    Free dyno hours quota remaining this month: 63h 35m (6%)
    Free dyno usage for this app: 309h 18m (30%)    
> 지정 앱의 dyno 사용량 확인

Heroku 같은 클라우드 서비스는 결국 무료/종량제 로 분류하여 요금을 결제하기에

무료 요금제를 이용할 경우 상시 허용된 만큼의 사용량을 체크하며 앱의 유지보수가 필요

또한, 더 이상 서비스를 하지 않거나 무료 요금제 범위를 넘어서는 사용량을 보이려 할 땐 앱을 삭제하거나 *Maintenance mode* 를 이용하여 해당 문제를 해결

## 전국무료급식소 API 호출
### 1. API 요청 트리거 생성
    $ npm i axios
```
let axios = require('axios');

let config = {
    method: 'get',
    url: process.env.API_URL,
    headers: {
        'Cookie': 'SCOUTER=; clientid='
    }
};

router.get('/', function (req, res) {
    axios(config)
        .then(async (response) => {
            console.log(JSON.stringify(response.data));
        })
        .catch(function (error) {
            console.log(error);
        });
});
```
Axios를 설치하고 

해당 axios를 통해 전국무료급식소 API를 호출하고 응답 값으로 전체 급식소 데이터를 JSON으로 출력하는 내용의 HTTP 트리거를 작성
### 2. 급식소 DB 설계
![제목 없음](https://user-images.githubusercontent.com/33346331/130317271-b1d3bc91-83f3-4cea-848d-6e23b3349750.png)

API 응답 값의 구성을 토대로 한 급식소 조회 관련 테이블 작성
### 3. 급식소 DB 파싱 및 저장

            const dataLength = response.data.response.body.items.length;
            for (let index = 0; index < dataLength; index++) {
                let readKitchen = JSON.stringify(response.data.response.body.items[index]);
                let data = JSON.parse(readKitchen);
전체 급식소 데이터 개수만큼 반복문을 돌려 데이터 하나 당 변수로 파싱하여

                await(await connection).query(
                    'INSERT INTO kitchen_table(fcltyNm, rdnmadr, lnmadr, phoneNumber, mlsvTrget, ml' +
                            'svTime, mlsvDate, operOpenDate, latitude, longitude) SELECT ?,?,?,?,?,?,?,?,?,' +
                            '? FROM DUAL WHERE NOT EXISTS(SELECT * FROM kitchen_table WHERE fcltyNm = ? AND' +
                            ' rdnmadr = ?)',
                    [
                        data.fcltyNm,
                        data.rdnmadr,
                        data.lnmadr,
                        data.phoneNumber,
                        data.mlsvTrget,
                        data.mlsvTime,
                        data.mlsvDate,
                        data.operOpenDate,
                        data.latitude,
                        data.longitude,
                        data.fcltyNm,
                        data.rdnmadr
                    ],
                    (err, results) => {
                        if (err) {
                            console.log('Insert query is now error by : ', err);
                            throw err;
                        }
                        console.log('Getting data : ', results);
                    }
                );
해당 변수를 이용해 급식소 데이터를 DB에 저장하는데 

급식소 이름과 지번주소를 저장하는 필드의 중복 요소를 검사하여 데이터가 중복되지 않은 내용의 DB로 구성되게 Insert 쿼리문 작성

또한, 저장 작업 시 비동기 처리로 하여

            res
                .status(200)
                .json({"status": "success!"});
모든 작업 완료 후 200 상태 코드 및 메시지를 응답으로 전송
### 4. 스케줄러 등록
![dashboard heroku com_apps_angelkitchen-1326_scheduler](https://user-images.githubusercontent.com/33346331/131645593-318c5a07-2449-46a6-b321-0283020a2a47.png)
해당 트리거를 하루 단위로 자동화 할 스케줄링을 등록

## REST API 서버 생성
### 1. NodeJS 프로젝트 생성
    $ npm init 
    $ npm i express
### 2. DB 연결
    $ npm i dotenv
    $ npm i mysql2
> mysql2는 비동기 처리도 가능
```
require('dotenv').config();
const mysql = require('mysql2/promise');

const connection = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PW,
    port: process.env.DB_PORT,
    database: process.env.DB_NAME,
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0,
});
module.exports = connection;
```
환경변수를 통해 DB 연결 값을 설정 하고 모듈로 처리

또한, Pool 연결요청으로써 사전에 Pool에 일정 수의 커넥션 연결준비를 갖춘다.
### 3. 모듈 라우터 그리고 미들웨어 처리
```
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;
const getData = require('./Router/getData');

app.use('/getdata', getData);

app.listen(port, () => {
    console.log(`Example app listening at http://localhost:${port}`);
});
```
엔드포인트 모듈 하나 당 라우팅 처리
    
    $ npm i cors
```
const cors = require('cors');

app.use(cors());
app.use(express.json());
```
또한, CORS 문제해결과 요청 값 JSON 파싱처리를 위해 연결 APP에 미들웨어를 작성

## 특정 개수만큼 급식소 조회
### 1. GET 메소드 생성
```
router.get('/', async (req, res) => {
    const kitchenCount = Math.abs(parseInt(req.query.kitchenCount, 10));
    // console.log(kitchenCount);
    if (!kitchenCount) {
        return res
            .status(400)
            .json({err: 'Incorrect request query'});
    }
```
GET 메소드를 통해 사용자로부터 급식소 조회 개수 값을 요청 값으로 받는데

Integer 유효성 검사와 값의 유무를 확인한 변수로 처리
### 2. kitchenCount 개의 급식소 조회 CRUD 작성
```
    let result = await(await connection).query(
        "SELECT * FROM kitchen_table LIMIT ?",
        [kitchenCount],
        (err, results) => {
            if (err) {
                console.log('readData, Select query is now error by : ', err);
                throw err;
            }
            console.log('Count kitchen : ', results);
        }
    );
    // console.log(result[0]);
    if (result[0].length == 0) {
        return res
            .status(404)
            .json({error: 'No result found'});
    }
    res
        .status(200)
        .send(result[0]);
```
처리된 변수를 이용해 해당 변수 값 만큼 급식소 데이터를 조회하고

404에러와 200성공 상태 코드에 따른 응답 전송

추가로 result의 0번지는 결과 값, 1번지는 버퍼 값이 들어가 있기에 전송에는 0번지만을 이용

## 반경내의 급식소 검색
사용자 위치 혹은 지도화면 중심의 좌표 값을 이용해 근처 반경의 급식소를 검색하고 

검색된 급식소의 위치 같은 정보를 사용자에게 넘겨주는 작업으로써
### 1. POST 메소드 생성
```
router.post('/', async (req, res) => {
    const lat = parseFloat(req.body.latitude);
    const lot = parseFloat(req.body.longitude);
    const distance = Math.abs(parseInt(req.body.distance, 10));
```
POST 메소드를 통해 사용자로부터 body 값으로 전송된 사용자의 위치 좌표 위도,경도 그리고 검색하고자 하는 반경 거리 값을 요청 값으로 받아

쓰고자 하는 타입으로 변환하여 유효성 검사를 마친 변수로 처리

    if (!lat) {
        return res
            .status(400)
            .json({err: 'Incorrect latitude'});
    } else if (!lot) {
        return res
            .status(400)
            .json({err: 'Incorrect longitude'});
    } else if (!distance) {
        return res
            .status(400)
            .json({err: 'Incorrect distance'});
    }
또한, 해당 변수가 없거나 타입의 유효성이 올바르지 못한 경우 400 에러 코드와 함께 작업 거부 메시지로 응답 처리
### 2. 반경 검색 관련 CRUD 작성
    let result = await(await connection).query(
        'SELECT *,(6371 * acos(cos(radians(?)) * cos(radians(latitude)) * cos(radians(l' +
                'ongitude) - radians(?)) + sin(radians(?)) * sin(radians(latitude)))) AS scanRe' +
                'sult FROM kitchen_table HAVING scanResult <= ? ORDER BY scanResult',
        [
            lat, lot, lat, distance
        ],
        (err, results) => {
            if (err) {
                console.log('scanKitchen, Select query is now error by : ', err);
                throw err;
            }
            console.log('Scan kitchen : ', results);
        }
    );
반경내의 급식소 검색 경우 하버사인 공식의 쿼리문을 이용하여 급식소 DB에 조회를 시도하는데

사용자의 위치에서부터 가까운 순서로 정렬하여 필터된 급식소들의 데이터를 결과로 저장

    if (result[0].length == 0) {
        return res
            .status(404)
            .json({err: 'No result found'});
    }
    res
        .status(201)
        .send(result[0]);
결과가 없을 경우의 에러코드와

있을 경우 201 성공 상태코드와 함께 결과 값을 응답으로 전송

## 지정 급식소 상세 조회
이름 혹은 지역 등 어느 경로 이던간에 검색을 통해 급식소를 조회할 때 응답하는 작업으로써
### 1. GET 메소드 생성
```
router.get('/', async (req, res) => {
    const kitchenName = req.query.kitchenName;
    const kitchenPlace = req.query.kitchenPlace;
```
GET 메소드를 통해 사용자로부터 요청 값을 받아들이는데

쿼리스트링 방식의 변수 처리

    if (!kitchenName && !kitchenPlace) {
        res
            .status(400)
            .json({err: 'Incorrect request query'});
    }
마찬가지로 변수의 유효성을 검사 및 400 에러코드 & 메시지 전송
### 2. 이름이 포함된 급식소만을 검색하는 CRUD 작성

    let result = await(await connection).query(
        'SELECT * FROM kitchen_table WHERE fcltyNm LIKE ? OR lnmadr LIKE ?',
        [
            '%' + kitchenName + '%',
            '%' + kitchenPlace + '%'
        ], // 요청 
        (err, results) => {
            if (err) {
                console.log('searchKitchen, Select query is now error by : ', err);
                throw err;
            }
            console.log('Search kitchen : ', results);
        }
    );
    // console.log(result[0]);
    if (result[0].length == 0) {
        return res
            .status(404)
            .json({err: 'No result found'});
    }
    res
        .status(201)
        .send(result[0]);
급식소 DB에 급식소 이름 혹은 지역 이름이 포함된 레코드만을 찾아 결과로 처리 및 응답으로 전송

## REST API 문서화
프론트 파트와의 REST API 서버 소통 관련한 다양한 플랫폼 중 *Swagger API* 를 이용하여 문서화 및 서버 정보를 전달하고 유지보수에 이용
### 1. swagger API 생성
```
$ npm i swagger-jsdoc 
$ npm i swagger-ui-express
```
> 주석에 swagger 태그를 추가해 문서화 하는 패키지

> 문서 ui 렌더링 패키지
```
const swaggerUi = require('swagger-ui-express');
const swaggereJsdoc = require('swagger-jsdoc');

const options = {
    swaggerDefinition: {
        info: {
            title: 'Angel-Kitchen API',
            version: '1.0.0',
            description: 'Angel-Kitchen APP backend API'
        },
        host: 'APP URL',
        basePath: '/',
        contact: {
            name : 'CT-1326',
            email: 'smw7567@gmail.com'
        }
    },
    apis: ['./Router/*.js']
};

const specs = swaggereJsdoc(options);

module.exports = {
    swaggerUi,
    specs
};
```
문서화 옵션을 정의
```
const {swaggerUi, specs} = require('./swagger');
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(specs));
```
연결 APP 인덱스 파일에 해당 모듈을 라우팅 처리

### 2. readData API 명세서 작성
#### 2.1 스키마 문서화
```
/**
 * @swagger
 * tags:
 *   name: readData
 *   description: 급식소 전체 혹은 지정 개수 만큼 조회
```
문서화 할 스키마의 태그 명칭을 생성하고 설명문을 추가
```
 * definitions:
 *   readResults:
 *     type: object
```
스키마의 모델 명칭을 생성하고 해당 모델의 타입 설정
```
 *     properties:
 *       id:
 *         type: integer
 *         description: primary key
 *       fcltyNm:
 *         type: string
 *         description: 급식소 이름
```
응답 작업 시 해당 문서에 보여줄 결과 값을 구성하는데 타입과 해당 값의 설명문으로 구성
#### 2.2 API 문서화
```
/**
 * @swagger
 * /readdata:
 *   get:
 *     tags: [readData]
 *     parameters:
 *        - in: query
 *          name: kitchenCount
 *          type: integer
 *          required: true
 *          description: 조회 하고자 하는 급식소 개수
```
문서화 할 API의 엔드포인트 주소를 지정하고

해당 API 문서 내용인 스키마의 태그를 지정

또한, 문서에 API의 요청 값인 파라미터 내용을 구성
```
 *     responses:
 *       200:
 *         description: 조회 성공
 *         schema:
 *          $ref: '#/definitions/readResults'
 *       400:
 *         description: 요청 값이 유효하지 않은 에러
 *         schema:
 *          type: object
 *          properties:
 *              error:
 *                  type: object
 *                  properties:
 *                      code:
 *                          type: integer
 *                          example: 400
 *                          description: 상태 코드
 *                      contents:
 *                          type: string
 *                          example: Incorrect request query
 *                          description: 에러 내용
```
응답 값 결과 내용을 상태 코드에 따라 구성 및 문서에 출력
### 3. scanKitchen API 명세서 작성
#### 3.1 스키마 문서화
[위의 내용과 다를게 없음](https://github.com/OpenSW-TeamLC/Angel-Kitchen_Server/wiki/Ver1.0-%EA%B0%9C%EB%B0%9C%EC%9D%BC%EC%A7%80#21-%EC%8A%A4%ED%82%A4%EB%A7%88-%EB%AC%B8%EC%84%9C%ED%99%94)
#### 3.2 API 문서화
```
/**
 * @swagger
 * /scankitchen:
 *   post:
 *     tags: [scanKitchen]
 *     parameters:
 *      - name: requestBody
 *        in: body
 *        description: 반경 내의 급식소 검색에 필요한 요청 내용
 *        required: true
 *        schema:
 *          type: object
 *          properties:
 *              latitude:
 *                  type: number
 *                  format: double
 *                  description: 사용자의 위도 값
 *              longitude:
 *                  type: number
 *                  format: double
 *                  description: 사용자의 경도 값
 *              distance:
 *                  type: integer
 *                  description: 검색하고자 하는 반경 값
```
이번 API는 POST 메소드인만큼

Body 값으로 요청 작업이 들어가기에

해당 문서에 파라미터를 in-body 속성으로 설정

또한, 값 하나당의 타입과 포맷 그리고 설명문으로 구성
### 4. searchKitchen API 명세서 작성
#### 4.1 스키마 문서화
#### 4.2 API 문서화
[같은 내용의 반복작업](https://github.com/OpenSW-TeamLC/Angel-Kitchen_Server/wiki/Ver1.0-%EA%B0%9C%EB%B0%9C%EC%9D%BC%EC%A7%80#21-%EC%8A%A4%ED%82%A4%EB%A7%88-%EB%AC%B8%EC%84%9C%ED%99%94)
- - -

TMI
===
Ver1.0 릴리즈 후

공모전 결과에 따라

- 모카 자동테스트

- 퍼포먼스 최적화

등 추가적인 작업 진행 여부를 결정