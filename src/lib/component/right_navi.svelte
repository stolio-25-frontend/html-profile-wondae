<script>
    import left_navi from "$lib/data/left_navi";
</script>

<div class="container">
    <div class="inner-navi">
        <form action="/serch" class="search-form">
            <input type="text" placeholder="검색">
            <button><img src="src/lib/assets/search.png" alt=""></button>
        </form>
         <div class="list">
            {#each  left_navi as navi}
                <div class="navi-item">
                    <p>{navi.name}</p>
                    <p style="color: grey;">{navi.view}</p>
                </div>
            {/each}
        </div>
    </div>
</div>

<style>
    .search-form {
        display: flex;
        align-items: center;
        height: 50px;
        border-radius: 5px;
        border: 1px solid grey;
    }
    input {
        width: 100%;
        height: 90%;
        padding-left: 10px;
        border: none;
        outline: none;
    }
    button{
        background: none;
        border: none;
    }
    .container{
        width: 100%;
        border: 1px solid grey;
        
    }
    .inner-navi{
        margin: 30px;
        display: flex;
        flex-direction: column;
    }
    .list {
        display: flex;
        flex-direction: column;
        margin-top: 20px;
    }
    .navi-item {
        width: 100%;
        display: flex;
        flex-direction: row;
        margin-bottom: 10px;
        border-bottom: 1px solid grey;
    }
    p{
        margin: 0;
    }
</style>