### 다음은 기본적인 카카오링크의 형식이다 url 대신 [kakaourl](https://github.com/idev-develop/KakaoBot/wiki/kakaourl%EC%97%90-%EA%B4%80%ED%95%98%EC%97%AC)을 넣을 수 있다

대부분의 버튼이 있는 메시지 (돈 보내기 등) 이 이에 해당된다

    attachment = {
        'C': {
            'BUL': [ #버튼 리스트
                {
                    'BU': {
                        'HL': True, #버튼 노란색 됨
                        'SR': 'both', #누구에게 버튼이 보이는지
                        'T': '버튼 이름', #버튼 이름
                    },
                    'L': { #버튼을 누르면 실행되는 함수
                        'LAA': False, #모든거 다
                        'LCA': "https://google.com", #안드로이드
                        'LCI': "https://google.com", #애플
                        'LCM': "https://google.com", #맥
                        'LCP': "https://google.com", #몰라
                        'LMO': "https://google.com", #모바일
                        'LPC': "https://google.com"  #PC
                    }
                }
            ],

            'BUT': 1, #버튼 정렬

            #피드

            'HD': { #제목 피드
                'TD': {
                    'D': '',
                    'T': '제목', #제목
                }
            },
            'IMT': { #이미지 있는 피드
                'THU': 'http://placehold.it/800x800?text=image', #이미지 링크
                'TD': {
                    'T': '피드 제목1', #피드 제목 1
                    'D': '피드 메시지1', #피드 메시지 1
                }
            },
            'SO': { #소셜피드
                'CM': 1, #뎃글 수
                'LK': 2, #좋아요 수
                'SH': 3, #공유 수
                'SB': 4, #몰라
                'VC': 5, #몰라
            },
            'TI': { #링크있는 피드 (?)
                'FT': True,
                'L': { #피드를 누르면 실행되는 함수
                    'LAA': False, #모든거 다
                    'LCA': '', #안드로이드
                    'LCI': '', #애플
                    'LCM': '', #맥
                    'LCP': '', #몰라
                    'LMO': '', #모바일
                    'LPC': '', #PC
                },
                'TD': {
                    'D': '피드 제목 2', #피드 제목 2
                    'T': '피드 메시지 2', #피드 메시지 2
                }
            },
            'THC': 0,
            'THL': [],
        },
        'P': {
            'VI': '6.4.5',
            'VM': '2.6.1',
            'VW': '2.3.5',
            'AD': False,
            'BT': False,
            'VA': '6.4.5',
            'DID': 'capri_3',
            'FW': False,
            'BC': True,
            'LOCK': False,
            'KV': True,
            'SNM': '카링 이름', #카링 이름
            'SIC': 'http://placehold.it/800x800?text=pic', #카링 이미지
            'L': {
                'LAA': False, #이건 딱히 어디 쓸모 있는지는 모르겠음 이미지를 누르면 들어가지는 링크같은데 의미가 없음
                'LCA': '',
                'LCI': '',
                'LCM': '',
                'LCP': '',
                'LMO': '',
                'LPC': '',
            },
            'ME': '카카오링크', #알림뜨는 메시지
            'RF': 'chat_bn',
            'SID': 'botdol', #아무거나 해도 됨
            'SL': { #카링 (아래있는 하얀색 줄) 누르면 실행되는 함수
                'LAA': False, #모든거 다
                'LCA': "https://google.com", #안드로이드
                'LCI': "https://google.com", #애플
                'LCM': "https://google.com", #맥
                'LCP': "https://google.com", #몰라
                'LMO': "https://google.com", #모바일
                'LPC': "https://google.com"  #PC
            },
            'TP': 'FEED',
            'WT': ''
        }
    }
    
    await chat.channel.sendChat("카카오링크",json.dumps(attachment),71) 
