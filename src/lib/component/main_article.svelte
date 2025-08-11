<div class="container">
    <img src="https://technology.riotgames.com/sites/default/files/articles/40/lcuheader3.png" alt="">
    <h3 style="color: red; margin-bottom: 0;">2016년 5월 16일</h3>
    <h1 style="font-size: 40px; margin: 0;">리그 오브 레전드 클라이언트 업데이트 아키텍쳐</h1>
    <p>안녕하세요! 저는 Riot에서 소프트웨어 아키텍트로 근무하는 Andrew McVeigh입니다.</p>
    <p>리그 오브 레전드 클라이언트 리엔지니어링의 마지막 단계에 있습니다 . 이번 업데이트의 이름은 리그 클라이언트 업데이트입니다. 이 글에서는 이번 업데이트의 소프트웨어 아키텍처를 간략하게 설명하고, 현재 (원래) 클라이언트의 몇 가지 한계점을 지적하며 저희가 내린 결정의 배경을 설명드리겠습니다. 최종 아키텍처를 완성하기까지의 과정은 기술적으로 매우 흥미로웠으며, 이 과정을 여러분과 공유하게 되어 기쁩니다!</p>
    <h1 style="font-size: 40px; margin: 0;"><strong>왜 클라이언트를 교체해야 하나요?</strong></h1>
    <p><a href="https://get.adobe.com/air/" style="color: red;">저희는 2008년에 Adobe AIR</a>
        라는 프런트엔드 기술을 기반으로 클라이언트를 개발했습니다 . Adobe AIR는 
        <a href="https://en.wikipedia.org/wiki/Real_Time_Messaging_Protocol" style="color: red;">RTMP</a> 세션 기반 네트워킹 프로토콜을 사용하여 서버와 통신합니다. 이 플랫폼은 저희에게 큰 도움이 되었습니다. 당시 HTML로는 불가능했던 애니메이션과 효과를 포함한 풍부한 멀티미디어 런타임을 제공했습니다. 또한, 크로스 플랫폼 지원 덕분에 아티스트와 디자이너가 부족한 팀에서도 화면 제작을 쉽게 할 수 있었습니다.</p>
    <p>7년이 흐른 2015년, AIR 클라이언트의 세 가지 문제가 매우 심각해졌습니다. 새로운 아키텍처는 무엇보다도 이러한 문제를 해결합니다.</p>
    <p><strong>문제 #1 - HTML5는 표준화되고 널리 채택된 플랫폼입니다.</strong></p>
    <p>순수 HTML5와 JavaScript는 실용적인 데스크톱 클라이언트 기술로 자리 잡았습니다. 이는 표준화된 워크플로 및 개발 도구, 그리고 풍부한 재능 있는 개발자 풀을 포함한 많은 이점을 제공합니다. 저희는 이 플랫폼과 이를 통해 제공되는 미디어 통합을 최대한 활용하고자 합니다.</p>
    <div style="text-align: center;"><img src="	https://technology.riotgames.com/sites/default/files/lcu_htmljs_in.png" alt="" style="width: 640px;"></div>
    <p><strong>문제 #2 - 플레이어는 게임 안팎에서 연결을 유지하고 싶어합니다.</strong></p>
    <p>백그라운드에서 실행 중일 때에도 리소스 사용량이 높기 때문에 AIR 클라이언트를 계속 실행 상태로 두고 싶지는 않겠지만, 온라인 연결에 대한 기대치는 지난 몇 년 동안 급격하게 바뀌었습니다. 플레이어는 게임 안팎에서 친구와 연결되기를 원합니다. 클라이언트가 열려 있는 PC 앞에 있지 않다는 이유만으로 게임 초대를 놓치는 일은 없어야 합니다. (이 문제는 <a href="http://na.leagueoflegends.com/en/site/2016-season-update/social.html#app" style="color: red;">모바일 앱</a> 에서도 해결하기 위해 노력하고 있습니다 .)</p>
    <div style="text-align: center;"><img src="	https://technology.riotgames.com/sites/default/files/lcu_connected_friends.png" alt="" style="width: 640px;"></div>
    <p><strong>문제 #3 - Riot 개발팀은 조화롭게 일하고 싶어합니다.</strong></p>
    <p>리그 오브 레전드(그리고 라이엇 게임즈)는 2008년 이후 엄청나게 성장했는데, 이렇게 많은 팀이 클라이언트에 이렇게 많은 기능을 추가하고 싶어 할 줄은 상상도 못 했습니다. 초기 코드베이스는 작고 응집력 있는 팀을 중심으로 구성되어 있었고, 기능 팀의 수가 늘어나면서 필요한 수준의 자율성과 독립성을 제공하지 못했습니다.</p>
    <p>개발팀 간의 충돌 문제는 사라지지 않았습니다. 새로운 기능을 추가할수록 문제는 더욱 심화되었습니다. 게다가, 저희는 여러 게임을 개발하는 스튜디오를 지향하고 있으며, 이는 여러 도전과 기회를 가져다줍니다.</p>
    <div style="text-align: center; margin-bottom: 20px;"><img src="https://technology.riotgames.com/sites/default/files/lcu_multiple_devs.png" alt="" style="width: 640px;"></div>
    <h1 style="font-size: 40px; margin: 0;"><strong>멋진 아키텍처를 향해 나아가다</strong></h1>
    <p>위의 문제를 해결하는 방법은 여러 가지가 있습니다. 예를 들어, (구형) AIR 브라우저를 유지하기 위해 기존 AIR 코드를 재구성하는 데 상당한 시간을 투자했습니다. 하지만 이 방법을 심도 있게 검토한 결과, 플랫폼을 변경하면 위의 문제를 더욱 강력하고 지속 가능한 방식으로 해결할 수 있다는 것을 깨달았습니다. <a href="http://www.joelonsoftware.com/articles/fog0000000069.html" style="color: red;">재작성의 위험성을</a> 충분히 인지하고 있었음에도 불구하고 , 장기적인 관점에서 플레이어에게 주는 이점이 위험보다 크다고 판단하여 이러한 결정을 내렸습니다.</p>
    <p>그래서 저희는 처음부터 다시 시작하여 <a href="https://bitbucket.org/chromiumembedded/cef" style="color: red;">Chromium Embedded Framework(CEF)</a>를 프런트엔드로 사용하기로 했습니다. 이를 통해 쉽게 맞춤설정할 수 있는 매우 강력한 HTML5 브라우저 구성 요소를 확보할 수 있었습니다.</p>
    <p>이제 우리가 어떻게 최종 아키텍처를 찾았는지 설명하겠습니다</p>
    <p><strong>A단계: JavaScript는 세계의 왕입니다!</strong></p>
    <p>우리의 초기 아이디어는 모든 작업을 JavaScript로 처리하는 것이었습니다.</p>
    <p><a href="https://nodejs.org/en/" style="color: red;">HTML과 JavaScript를 사용하여 UI를 구축할 계획이었기 때문에, 처음에는 모든 비즈니스 및 통신 로직을 JavaScript로 구현하면 아키텍처를 단순화하고 일관성을 유지할 수 있을 것이라고 생각했습니다. (UI와 서비스 간의 이러한 균일성을 추구하는 것이 Node.js</a>와 같은 플랫폼의 핵심입니다 .)</p>
    <p>따라서 JavaScript를 사용하여 RTMP를 통해 원격 호출을 호출하고 비동기 응답을 처리할 수 있는 간단하고 최소한의 C++ 라이브러리를 개발했습니다. RTMP는 현재 규모에 적합하고, 클라이언트를 변경하는 동시에 통신 프로토콜을 변경하고 싶지 않았기 때문에 RTMP를 유지했습니다.</p>
    <p>
        몇 가지 내부 프로토타입을 기반으로 우리는 
        <a href="https://en.wikipedia.org/wiki/Single-page_application" style="color: red;">단일 페이지 애플리케이션</a>
        프레임워크 로
        <a href="https://github.com/emberjs/ember.js" style="color: red;">ember.js를</a>
        사용하고 , 데이터 계층으로
        <a href="https://github.com/orbitjs/ember-orbit" style="color: red;">ember-orbit을 사용하기로 결정했습니다.</a>
    </p>
    <div style="text-align: center; margin-bottom: 20px;"><img src="https://technology.riotgames.com/sites/default/files/lcu_architecture_1.png" alt="" style="width: 640px;"></div>
    <p>이렇게 간단한 일이 뭐가 잘못될 수 있겠어요? 글쎄요, 알고 보니 꽤 많은 문제가 있었죠.</p>
    <p>웹 계층에서 모든 비동기 작업을 처리해야 했기 때문에 JavaScript 코드가 매우 복잡해졌습니다. 게다가 플레이어 상태도 JavaScript에 저장되어 메모리 사용량을 최소화하기 어려웠습니다.</p>
    <p>따라서 이 아키텍처는 문제 1은 해결했지만, 문제 2나 3은 해결하지 못했습니다. 내부 개발자 만족도 조사 결과, 이런 방식으로 개발하는 것이 AIR 클라이언트보다 생산성이 떨어지는 것으로 나타났습니다. 아야!</p>
    <p><strong>B단계: 웹 앱을 다시 발견했습니다(하지만 데스크톱에서요)!</strong></p>
    <p>다음 단계는 C++로 마이크로서비스를 제공하고, 비동기 게임 프로토콜을 REST 리소스 세트로 제공하는 것이었습니다.</p>
    <p>일반적인 웹 애플리케이션이 어떻게 설계되는지 고민하던 중, 중간 계층이 부족하다는 것을 깨달았습니다. RTMP 프로토콜을 <a href="https://en.wikipedia.org/wiki/Representational_state_transfer" style="color: red;">REST</a> 리소스로 제공하는 마이크로서비스 계층(여전히 플레이어 데스크톱에서 실행 중)을 구축하여 JavaScript를 많은 비동기 작업으로부터 분리했습니다. 웹소켓을 사용하여 UI로 이벤트를 처리했습니다. 이 마이크로서비스 계층을 "기반"이라고 불렀습니다.</p>
    <div style="text-align: center; margin-bottom: 20px;"><img src="https://technology.riotgames.com/sites/default/files/lcu_architecture_2.png" alt="" style="width: 640px;"></div>
    <p>아래는 일부 파운데이션 패처 리소스에 대한 <a href="http://petstore.swagger.io/" style="color: red;">Swagger UI</a>를 보여주는 그림입니다 . 이러한 구성 덕분에 JavaScript 코드가 크게 간소화되었고, 개발자들은 이제 표준 웹 기술을 사용할 수 있게 되었습니다.</p>
    <div style="text-align: center; margin-bottom: 20px;"><img src="https://technology.riotgames.com/sites/default/files/lcu_swagger.jpg" alt="" style="width: 640px;"></div>
    <p>이 아키텍처의 또 다른 이점을 발견했습니다. 클라이언트를 최소화했을 때 CEF UI(및 모든 JavaScript VM)를 종료하고 파운데이션만 남길 수 있었습니다. 이는 파운데이션이 정식 상태를 유지하기 때문에 가능했습니다. 즉, 전체 UI는 GET을 사용하여 재구성할 수 있습니다. 파운데이션은 메모리에서 약 20MB만 차지하는데, 이는 인터넷 고양이 사진 몇 장 정도의 크기입니다. 게임에 접속한 후 클라이언트를 다시 종료할 필요가 없어집니다(현재 일부 플레이어들이 메모리 절약을 위해 하는 것처럼).</p>
    <p>이를 통해 "항상 사용 가능한" 클라이언트라는 비전을 구축할 수 있었고, 이는 두 번째 문제를 해결합니다. Foundation은 게임 초대나 친구 요청을 알리기 위해 백그라운드에서도 시스템 트레이 알림을 표시할 수 있습니다.</p>
    <p><strong>C단계: 아직도 발을 딛고 서 있다…</strong></p>
    <p>다음 단계는 확장 가능한 아키텍처를 추가하는 것이었습니다.</p>
    <p>팀들이 마이크로서비스와 기능을 개발하기 시작하면서 새로운 문제가 발생했습니다. 팀들이 종종 동일한 코드를 업데이트하면서 서로 충돌하는 상황이었습니다.</p>
    <p>확장성에 대한 비유를 들어보겠습니다. 열 명에게 책 한 권을 쓰라고 했다고 상상해 보세요. 각 챕터(예: 2장: "초보자 리그")를 모두 함께 쓰라고 한다면, 정말 악몽 같은 일이 될 겁니다. 서로의 문장을 바꿔가며 써야 하니까요. 그래서 각자에게 한 챕터씩(예: 5장: "마스터리", 6장: "룬")을 나눠서 쓰는 것이 합리적입니다. 이렇게 하면 각자 같은 책을 독립적으로 작업할 수 있습니다. 물론, 이 책의 핵심은 독자들이 읽기 편하도록 일관성 있게 만드는 것입니다.</p>
    <p>클라이언트 업데이트에서도 비슷한 문제에 직면했습니다. 팀들이 각자 기능을 추가하면서도 공유 코드와 프레임워크를 조정해야 하는 경우가 너무 많았습니다. 각 팀의 독립성을 최대한 유지하기 위한 아키텍처 패턴이 필요했습니다.</p>
    <p><a href="http://intrinsarc.com/downloads/extensible-applications-amcveigh-6-Dec-09.pdf" style="color: red;">저는 확장성 아키텍처</a>
         작업에 많은 시간을 투자했으며 , 이러한 아키텍처가 개발자 충돌 문제를 얼마나 효과적으로 해결하는지 잘 알고 있습니다. 아키텍처를 단순하게 유지하기 위해 , 
        <a href="https://eclipse.org/articles/Article-Plug-in-architecture/plugin_architecture.html" style="color: red;">검증된 확장성 접근 방식</a>
         인 플러그인을 변형하여 사용했습니다 . 플러그인은 소유권, 개발, 테스트, 배포의 독립적인 단위입니다. 각 플러그인은 
         <a href="http://semver.org/" style="color: red;">semver를</a> 준수하며 , 의존하는 다른 플러그인과 버전을 명시해야 하므로 아키텍처가 명확하게 유지됩니다. 이 스타일을 완전히 명시적인 종속성 그래프로 보강하여 모든 플러그인의 연결 방식을 나타냅니다.</p>
    <p>UI 화면이나 기능은 프런트엔드(FE) 플러그인에 들어가고, C++ 통신 로직은 (다소 헷갈리는 이름이지만) 백엔드(BE) 플러그인에 들어갑니다. 두 플러그인 모두 새 클라이언트 내부에 존재합니다. 프런트엔드와 백엔드라는 용어를 사용한 이유는 단일 데스크톱 프로세스 내부에 존재하더라도 아키텍처가 일반적인 클라이언트-서버 아키텍처를 모방하기 때문입니다.</p>
    <p>그런 다음 플레이어가 보유한 권한에 따라 플레이어에게 선택된 플러그인 세트를 설정할 수 있습니다. 권한은 지역별 기능을 제어하는 데 사용되며, 새로운 게임에 대한 액세스 권한을 부여하는 데에도 사용됩니다.</p>
    <div style="text-align: center; margin-bottom: 20px;"><img src="https://technology.riotgames.com/sites/default/files/lcu_architecture_3.png" alt="" style="width: 640px;"></div>
    <p>이 아키텍처로 전환하는 과정에서 모놀리식 JavaScript 데이터 계층을 재구성해야 했습니다. REST 리소스를 나타내는 객체들의 단일 연결 그래프를 유지하기 위해 ember-orbit을 사용하고 있었습니다. 이는 다른 팀들이 서비스 호출 대신 객체 링크를 통해 서로의 데이터에 접근할 수 있다는 것을 의미했기 때문에 저희에게 큰 골칫거리였습니다. 이는 결합도가 너무 높았습니다.</p>
    <p>그래서 Orbit 사용을 중단하고 각 프런트엔드 플러그인이 소유한 간단한 리소스 캐시를 사용했습니다. 이 모든 작업으로 인해 복잡성이 상당히 감소했습니다.</p>
    <p><strong>D단계: N명의 JavaScript 개발자에게 가장 선호하는 MVC 프레임워크를 물어보세요. N+1개의 답변을 얻으세요.</strong></p>
    <p>각 기능 팀이 자체 JavaScript 프레임워크를 선택하도록 허용했습니다.</p>
    <p>이제 우리는 훨씬 더 생산적인 아키텍처를 갖추게 되었고, 각 팀은 책임을 명확히 분리하여 화면과 서비스를 빠르게 만들 수 있게 되었습니다.</p>
    <p>하지만 개발자 문제가 있었습니다. 일부 팀은 Ember.js를 정말 싫어해서 웹 컴포넌트를 직접 사용하고 싶어 했습니다. 다른 팀들은 이미 다양한 프레임워크로 작성된 자체 웹 앱을 보유하고 있어서 새 클라이언트에 호스팅하고 싶어 했습니다.</p>    
    <p>이 시점에서 우리는 개발자의 편의를 위해 "모두를 위한 Ember.js" 규칙을 완화하는 데 여전히 주저하고 있었습니다. Ember를 단일 임베디드 프레임워크로 간주하는 가정을 없애려면 상당한 노력이 필요했습니다.</p>
    <p>전환점은 Riot 규모의 기업에서 클라이언트 플랫폼으로는 모든 사용자에게 동일한 버전 의 Ember를 강제로 적용할 수 없다는 것을 깨달았을 때였습니다. 힘든 과정이었지만, 결국 각 플러그인이 자체 프레임워크를 가질 수 있도록 클라이언트를 설계하게 되었습니다 . JavaScript 프레임워크는 각 프런트엔드 플러그인의 영역에 포함되었습니다.</p>
    <p>위의 핵심 단어는 잠재적으로 입니다 . 일관성을 위해 대부분의 기능에 Ember를 사용하고 있지만, 기술적으로 더 이상 필수는 아닙니다.</p>
    <p><strong>최종 아키텍처</strong></p>
    <p>업데이트된 클라이언트의 타겟 아키텍처는 이제 세 가지 기존 문제를 잘 해결합니다. 여러 팀이 불필요한 종속성 없이 HTML5 기반 기능을 독립적으로 제공할 수 있도록 지원하는 엔진이며, 지원 통신 인프라를 통해 플레이어 간 연결 상태를 유지할 수 있도록 합니다. 사실상 C++ 마이크로서비스 및 JavaScript 웹앱을 위한 호스팅 엔진으로, 플레이어의 권한에 따라 플러그인 선택이 개인화되고 동적으로 이루어집니다.</p>
    <p>위에 언급된 개발자 만족도 조사를 다시 실시한 결과, 상황이 약 15% 정도 개선되었고 빠르게 상승하고 있음을 확인했습니다. 좋습니다!</p>
    <div style="text-align: center; margin-bottom: 20px;"><img src="https://technology.riotgames.com/sites/default/files/lcu_architecture_4.png" alt="" style="width: 640px;"></div>
    <p>개발자 중 한 명이 "데스크톱에 데이터센터를 만들었다"고 했습니다. 다른 관점에서는, Github의 CEF 기반 확장 가능 텍스트 편집기인 
        <a href="https://github.com/atom/atom" style="color: red;">
            Atom 과 같은 게임 클라이언트를 만들었다는 것을 깨달았습니다. Electron
        </a>
        프레임워크를 기반으로 한 흥미로운 작업이었고, 처음부터 이렇게 될 줄은 상상도 못 했습니다.</p>
    <p>이 글에서 명확하게 다루지 않은 질문들이 많습니다. 예를 들어, 기능들이 서로 엮이지 않고 매끄럽게 상호 작용하도록 하는 방법, HTML5를 사용하여 게임 수준의 효과를 구현하는 방법, 그리고 기능들을 독립적으로 배포하는 방법 등이 있습니다. 이러한 질문들은 그 자체로 흥미로운 영역이며, 많은 분들이 관심을 가져주신다면 기꺼이 더 자세히 이야기해 드리겠습니다. 댓글로 알려주세요!</p>

</div>

<style>
    .container {
        width: 100%;
        height: 100%;
        display: flex;
        flex-direction: column;
    }

    img {
        width: 100%;
        align-items: center;
        height: auto;
    }
</style>