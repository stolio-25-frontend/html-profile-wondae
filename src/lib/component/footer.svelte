
<div class="container">
    <div class="inner-container">
        <div class="logo"><img src="https://technology.riotgames.com/sites/all/themes/riot_games_engineering/images/logo-stacked-white.png" alt=""></div>
        <div class="right">
            <div class="column">
                <h4>회사</h4>
                <p>경력 내용</p>
                <p>소식</p>
                <p>법률적인 횡설수설</p>
                <p>보안</p>
                <p>연락처 정보</p>
            </div>
            <div class="column">
                <h4>경력</h4>
                <p>우리와 함께 폭동을 일으키자</p>
                <p>공석 검색</p>
            </div>
            <div class="column">
                <h4>소셜네트워크</h4>
            </div>
        </div>
    </div>
</div>

<style>
    .inner-container {
        display: flex;
        width: 100%;
        padding: 60px;
        padding-top: 150px;
        justify-content: space-between;
    }
    .container{
        width: 80%;
        height: 400px;
        display: flex;
        justify-content: center;
        background: linear-gradient(to bottom,#F8F8FA,#1F232E,#1F232E,#1F232E,#1F232E);
        margin-left: 10%;
    }
    .column {
        width: 100px;
        height: 100%;
        display: flex;
        flex-direction: column;
    }
    .right {
        display: flex;
        justify-content: space-between;
        width: 400px;
    }
    p{
        margin: 0;
        color: white;
    }
    h4{
        color: white;
        margin-bottom: 20px;
        margin-top: 0;
    }
    p:hover {
       color: red;
       border-bottom: 1px solid red;
    }
</style>