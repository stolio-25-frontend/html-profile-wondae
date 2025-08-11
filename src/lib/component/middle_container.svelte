<script>
    import RightNavi from "$lib/component/right_navi.svelte";
    import MainArticle from "$lib/component/main_article.svelte";
</script>

<div class="main-container">
    <div class="inner-container">   
        <div class="left"><MainArticle /></div> 
        <div class="right"><RightNavi /></div>
    </div>

</div>

<style>
    .main-container {
        margin-top: 10%;
        display: flex;
        width: 80%;
        height: 100%;
        margin-left: 10%;
        background-color: #F8F8FA;
    }
    .inner-container{
        width: 100%;
        padding: 65px;
        display: flex;
    }
    .left {
        width: 70%;
        height: 100%;
        padding-right: 40px;
    }
    .right {
        width: 30%;
        height: 100%;
    }
</style>
