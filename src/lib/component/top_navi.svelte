<div class="top-navi">
    <div class="inner-navi">
        <div class="logo">
            <img src="src/lib/assets/logo.png" alt="" class="logo-img">
        </div>
        <div class="list">
            <ul>
                <li>라이엇 스토리</li>
                <li>경력</li>
                <li>게임들</li>
                <li>소식</li>
            </ul>
        </div>
    </div>
</div>

<style>
    .top-navi {
        display: flex;
        position: fixed;
        top: 0;
        left: 0;
        width: 80%;
        height: 60px;
        background-color: rgba(0, 0, 0, .85);
        z-index: 1000;
        margin-left: 10%;
        height: 84px;
    }
    .inner-navi {
        width: 100%;
        display: flex;
        margin-left: 40px;
        margin-right: 40px;
        height: 100%;
        border-top: 2px solid red;
        justify-content: space-between;
    }
    .logo{
        display: flex;
        align-items: center;
        height: 100%;
    }
    .logo-img {
        display: flex;
        align-items: center;
        height: 55%;
        margin-left: 10px;
    }
    ul{
        display: flex;
        align-items: center;
        height: 100%;
        margin: 0;
    }
    li{
        color: white;
        list-style: none;
        display: inline-block;
        margin-left: 30px;
        margin-right: 30px;
    }
    li:hover {
        border-bottom: 2px solid red;
    }
</style>