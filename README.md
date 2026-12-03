
오픈소스 SW과제

이름:송현준
나이:20
학년:1
학번:2026115937






















문제 분석:git허브의 오픈소스인 Vision Encoder Models을 사용해봄으로 써 오픈소스의 사용능력을 기르는것
실습 목표:1.문제없이 진행되었나 2.문제가 발생했다면 왜 발생한것이었나 3.다른 오픈소스또한 이렇게 사용할수있겠느냐 
실습 내용:

 

(timm) C:\Users\iborg\OneDrive\문서\GitHub\과제2\pytorch-image-models>python inference.py --data-dir ./images --model  mobilenetv3_large_100 --pretrained --device cpu --topk 5 --workers 0 --batch-size 5
Running inference in float32. AMP not enabled.
Loading pretrained weights from Hugging Face hub (timm/mobilenetv3_large_100.ra_in1k)
HTTP Request: HEAD https://huggingface.co/timm/
mobilenetv3_large_100.ra_in1k/resolve/main/model.safetensors "HTTP/1.1 302 Found"
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
WARNING: Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
[timm/mobilenetv3_large_100.ra_in1k] Safe alternative available for 'pytorch_model.bin' (as 'model.safetensors'). Loading weights using safetensors.
Model mobilenetv3_large_100 created, param count: 5483032
Predict: [0/1] Time 0.207 (0.207)
--result
{
    "IE002327383_STD.jpeg":{
        "label":[
            "ox",#이거는 소
            "sorrel",
            "oxcart",
            "water buffalo, water ox, Asiatic buffalo, Bubalus bubalis",
            "hartebeest"
        ],
        "prob":[
            0.8563830853,
            0.0460902974,
            0.0165312551,
            0.0105139697,
            0.0043684612
        ]
    },
    "images1.jpeg":{
        "label":[
            "ground beetle, carabid beetle",#장수풍뎅이사진
            "rhinoceros beetle",
            "tiger beetle",
            "long-horned beetle, longicorn, longicorn beetle",
            "leaf beetle, chrysomelid"
        ],
        "prob":[
            0.5030537248,
            0.3879379928,
            0.0208277646,
            0.0129654277,
            0.0128715979
        ]
    },
    "images (1).jpeg":{
        "label":[
            "rock crab, Cancer irroratus",#꽃게 사진
            "king crab, Alaska crab, Alaskan king crab, Alaska king crab, Paralithodes camtschatica",
            "Dungeness crab, Cancer magister",
            "American lobster, Northern lobster, Maine lobster, Homarus americanus",
            "spiny lobster, langouste, rock lobster, crawfish, crayfish, sea crawfish"
        ],
        "prob":[
            0.4399258494,
            0.3146191835,
            0.1507082283,
            0.0048015621,
            0.0047469349
        ]
    },
    "images.jpeg":{
        "label":[
            "white wolf, Arctic wolf, Canis lupus tundrarum",#개
            "Eskimo dog, husky",
            "Siberian husky",
            "dingo, warrigal, warragal, Canis dingo",
            "timber wolf, grey wolf, gray wolf, Canis lupus"
        ],
        "prob":[
            0.3989460766,
            0.2233221978,
            0.1153254285,
            0.0281960908,
            0.021596726
        ]
    },
    "Vp3TBwmb60pQsyp0kHiJu4z5tKzL2hCWp6O3SdveA8y_ICamFSc68racG_8OmLRCLoVnzR92QxShIf9RtAMdZg.jpg":{
        "label":[
            "barracouta, snoek",#연어
            "gar, garfish, garpike, billfish, Lepisosteus osseus",
            "tench, Tinca tinca",
            "coho, cohoe, coho salmon, blue jack, silver salmon, Oncorhynchus kisutch",
            "sturgeon"
        ],
        "prob":[
            0.2614930272,
            0.1631918997,
            0.1178831384,
            0.0980730727,
            0.0805305094
        ]
    }
}

결과 고찰:pandas가 없어서 오류가난것들과 중간에 실수해서 다운로드가 안된것(오타 고치니 정상수행됨),conda create(가상환경 생성), conda activate(가상환경 활성화), git clone(외부 저장소에 있는거 복제 ), pip install -r(필수 패키지 일괄설치)

오픈소스 SW과제

이름:송현준
나이:20
학년:1
학번:2026115937






















문제 분석:git허브의 오픈소스인 Vision Encoder Models을 사용해봄으로 써 오픈소스의 사용능력을 기르는것
실습 목표:1.문제없이 진행되었나 2.문제가 발생했다면 왜 발생한것이었나 3.다른 오픈소스또한 이렇게 사용할수있겠느냐 
실습 내용:

 

(timm) C:\Users\iborg\OneDrive\문서\GitHub\과제2\pytorch-image-models>python inference.py --data-dir ./images --model  mobilenetv3_large_100 --pretrained --device cpu --topk 5 --workers 0 --batch-size 5
Running inference in float32. AMP not enabled.
Loading pretrained weights from Hugging Face hub (timm/mobilenetv3_large_100.ra_in1k)
HTTP Request: HEAD https://huggingface.co/timm/
mobilenetv3_large_100.ra_in1k/resolve/main/model.safetensors "HTTP/1.1 302 Found"
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
WARNING: Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
[timm/mobilenetv3_large_100.ra_in1k] Safe alternative available for 'pytorch_model.bin' (as 'model.safetensors'). Loading weights using safetensors.
Model mobilenetv3_large_100 created, param count: 5483032
Predict: [0/1] Time 0.207 (0.207)
--result
{
    "IE002327383_STD.jpeg":{
        "label":[
            "ox",#이거는 소
            "sorrel",
            "oxcart",
            "water buffalo, water ox, Asiatic buffalo, Bubalus bubalis",
            "hartebeest"
        ],
        "prob":[
            0.8563830853,
            0.0460902974,
            0.0165312551,
            0.0105139697,
            0.0043684612
        ]
    },
    "images1.jpeg":{
        "label":[
            "ground beetle, carabid beetle",#장수풍뎅이사진
            "rhinoceros beetle",
            "tiger beetle",
            "long-horned beetle, longicorn, longicorn beetle",
            "leaf beetle, chrysomelid"
        ],
        "prob":[
            0.5030537248,
            0.3879379928,
            0.0208277646,
            0.0129654277,
            0.0128715979
        ]
    },
    "images (1).jpeg":{
        "label":[
            "rock crab, Cancer irroratus",#꽃게 사진
            "king crab, Alaska crab, Alaskan king crab, Alaska king crab, Paralithodes camtschatica",
            "Dungeness crab, Cancer magister",
            "American lobster, Northern lobster, Maine lobster, Homarus americanus",
            "spiny lobster, langouste, rock lobster, crawfish, crayfish, sea crawfish"
        ],
        "prob":[
            0.4399258494,
            0.3146191835,
            0.1507082283,
            0.0048015621,
            0.0047469349
        ]
    },
    "images.jpeg":{
        "label":[
            "white wolf, Arctic wolf, Canis lupus tundrarum",#개
            "Eskimo dog, husky",
            "Siberian husky",
            "dingo, warrigal, warragal, Canis dingo",
            "timber wolf, grey wolf, gray wolf, Canis lupus"
        ],
        "prob":[
            0.3989460766,
            0.2233221978,
            0.1153254285,
            0.0281960908,
            0.021596726
        ]
    },
    "Vp3TBwmb60pQsyp0kHiJu4z5tKzL2hCWp6O3SdveA8y_ICamFSc68racG_8OmLRCLoVnzR92QxShIf9RtAMdZg.jpg":{
        "label":[
            "barracouta, snoek",#연어
            "gar, garfish, garpike, billfish, Lepisosteus osseus",
            "tench, Tinca tinca",
            "coho, cohoe, coho salmon, blue jack, silver salmon, Oncorhynchus kisutch",
            "sturgeon"
        ],
        "prob":[
            0.2614930272,
            0.1631918997,
            0.1178831384,
            0.0980730727,
            0.0805305094
        ]
    }
}

결과 고찰:pandas가 없어서 오류가난것들과 중간에 실수해서 다운로드가 안된것(오타 고치니 정상수행됨),conda create(가상환경 생성), conda activate(가상환경 활성화), git clone(외부 저장소에 있는거 복제 ), pip install -r(필수 패키지 일괄설치)

오픈소스 SW과제

이름:송현준
나이:20
학년:1
학번:2026115937






















문제 분석:git허브의 오픈소스인 Vision Encoder Models을 사용해봄으로 써 오픈소스의 사용능력을 기르는것
실습 목표:1.문제없이 진행되었나 2.문제가 발생했다면 왜 발생한것이었나 3.다른 오픈소스또한 이렇게 사용할수있겠느냐 
실습 내용:

 

(timm) C:\Users\iborg\OneDrive\문서\GitHub\과제2\pytorch-image-models>python inference.py --data-dir ./images --model  mobilenetv3_large_100 --pretrained --device cpu --topk 5 --workers 0 --batch-size 5
Running inference in float32. AMP not enabled.
Loading pretrained weights from Hugging Face hub (timm/mobilenetv3_large_100.ra_in1k)
HTTP Request: HEAD https://huggingface.co/timm/
mobilenetv3_large_100.ra_in1k/resolve/main/model.safetensors "HTTP/1.1 302 Found"
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
WARNING: Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
[timm/mobilenetv3_large_100.ra_in1k] Safe alternative available for 'pytorch_model.bin' (as 'model.safetensors'). Loading weights using safetensors.
Model mobilenetv3_large_100 created, param count: 5483032
Predict: [0/1] Time 0.207 (0.207)
--result
{
    "IE002327383_STD.jpeg":{
        "label":[
            "ox",#이거는 소
            "sorrel",
            "oxcart",
            "water buffalo, water ox, Asiatic buffalo, Bubalus bubalis",
            "hartebeest"
        ],
        "prob":[
            0.8563830853,
            0.0460902974,
            0.0165312551,
            0.0105139697,
            0.0043684612
        ]
    },
    "images1.jpeg":{
        "label":[
            "ground beetle, carabid beetle",#장수풍뎅이사진
            "rhinoceros beetle",
            "tiger beetle",
            "long-horned beetle, longicorn, longicorn beetle",
            "leaf beetle, chrysomelid"
        ],
        "prob":[
            0.5030537248,
            0.3879379928,
            0.0208277646,
            0.0129654277,
            0.0128715979
        ]
    },
    "images (1).jpeg":{
        "label":[
            "rock crab, Cancer irroratus",#꽃게 사진
            "king crab, Alaska crab, Alaskan king crab, Alaska king crab, Paralithodes camtschatica",
            "Dungeness crab, Cancer magister",
            "American lobster, Northern lobster, Maine lobster, Homarus americanus",
            "spiny lobster, langouste, rock lobster, crawfish, crayfish, sea crawfish"
        ],
        "prob":[
            0.4399258494,
            0.3146191835,
            0.1507082283,
            0.0048015621,
            0.0047469349
        ]
    },
    "images.jpeg":{
        "label":[
            "white wolf, Arctic wolf, Canis lupus tundrarum",#개
            "Eskimo dog, husky",
            "Siberian husky",
            "dingo, warrigal, warragal, Canis dingo",
            "timber wolf, grey wolf, gray wolf, Canis lupus"
        ],
        "prob":[
            0.3989460766,
            0.2233221978,
            0.1153254285,
            0.0281960908,
            0.021596726
        ]
    },
    "Vp3TBwmb60pQsyp0kHiJu4z5tKzL2hCWp6O3SdveA8y_ICamFSc68racG_8OmLRCLoVnzR92QxShIf9RtAMdZg.jpg":{
        "label":[
            "barracouta, snoek",#연어
            "gar, garfish, garpike, billfish, Lepisosteus osseus",
            "tench, Tinca tinca",
            "coho, cohoe, coho salmon, blue jack, silver salmon, Oncorhynchus kisutch",
            "sturgeon"
        ],
        "prob":[
            0.2614930272,
            0.1631918997,
            0.1178831384,
            0.0980730727,
            0.0805305094
        ]
    }
}

결과 고찰:pandas가 없어서 오류가난것들과 중간에 실수해서 다운로드가 안된것(오타 고치니 정상수행됨),conda create(가상환경 생성), conda activate(가상환경 활성화), git clone(외부 저장소에 있는거 복제 ), pip install -r(필수 패키지 일괄설치)

오픈소스 SW과제

이름:송현준
나이:20
학년:1
학번:2026115937






















문제 분석:git허브의 오픈소스인 Vision Encoder Models을 사용해봄으로 써 오픈소스의 사용능력을 기르는것
실습 목표:1.문제없이 진행되었나 2.문제가 발생했다면 왜 발생한것이었나 3.다른 오픈소스또한 이렇게 사용할수있겠느냐 
실습 내용:

 

(timm) C:\Users\iborg\OneDrive\문서\GitHub\과제2\pytorch-image-models>python inference.py --data-dir ./images --model  mobilenetv3_large_100 --pretrained --device cpu --topk 5 --workers 0 --batch-size 5
Running inference in float32. AMP not enabled.
Loading pretrained weights from Hugging Face hub (timm/mobilenetv3_large_100.ra_in1k)
HTTP Request: HEAD https://huggingface.co/timm/
mobilenetv3_large_100.ra_in1k/resolve/main/model.safetensors "HTTP/1.1 302 Found"
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
WARNING: Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
[timm/mobilenetv3_large_100.ra_in1k] Safe alternative available for 'pytorch_model.bin' (as 'model.safetensors'). Loading weights using safetensors.
Model mobilenetv3_large_100 created, param count: 5483032
Predict: [0/1] Time 0.207 (0.207)
--result
{
    "IE002327383_STD.jpeg":{
        "label":[
            "ox",#이거는 소
            "sorrel",
            "oxcart",
            "water buffalo, water ox, Asiatic buffalo, Bubalus bubalis",
            "hartebeest"
        ],
        "prob":[
            0.8563830853,
            0.0460902974,
            0.0165312551,
            0.0105139697,
            0.0043684612
        ]
    },
    "images1.jpeg":{
        "label":[
            "ground beetle, carabid beetle",#장수풍뎅이사진
            "rhinoceros beetle",
            "tiger beetle",
            "long-horned beetle, longicorn, longicorn beetle",
            "leaf beetle, chrysomelid"
        ],
        "prob":[
            0.5030537248,
            0.3879379928,
            0.0208277646,
            0.0129654277,
            0.0128715979
        ]
    },
    "images (1).jpeg":{
        "label":[
            "rock crab, Cancer irroratus",#꽃게 사진
            "king crab, Alaska crab, Alaskan king crab, Alaska king crab, Paralithodes camtschatica",
            "Dungeness crab, Cancer magister",
            "American lobster, Northern lobster, Maine lobster, Homarus americanus",
            "spiny lobster, langouste, rock lobster, crawfish, crayfish, sea crawfish"
        ],
        "prob":[
            0.4399258494,
            0.3146191835,
            0.1507082283,
            0.0048015621,
            0.0047469349
        ]
    },
    "images.jpeg":{
        "label":[
            "white wolf, Arctic wolf, Canis lupus tundrarum",#개
            "Eskimo dog, husky",
            "Siberian husky",
            "dingo, warrigal, warragal, Canis dingo",
            "timber wolf, grey wolf, gray wolf, Canis lupus"
        ],
        "prob":[
            0.3989460766,
            0.2233221978,
            0.1153254285,
            0.0281960908,
            0.021596726
        ]
    },
    "Vp3TBwmb60pQsyp0kHiJu4z5tKzL2hCWp6O3SdveA8y_ICamFSc68racG_8OmLRCLoVnzR92QxShIf9RtAMdZg.jpg":{
        "label":[
            "barracouta, snoek",#연어
            "gar, garfish, garpike, billfish, Lepisosteus osseus",
            "tench, Tinca tinca",
            "coho, cohoe, coho salmon, blue jack, silver salmon, Oncorhynchus kisutch",
            "sturgeon"
        ],
        "prob":[
            0.2614930272,
            0.1631918997,
            0.1178831384,
            0.0980730727,
            0.0805305094
        ]
    }
}

결과 고찰:pandas가 없어서 오류가난것들과 중간에 실수해서 다운로드가 안된것(오타 고치니 정상수행됨),conda create(가상환경 생성), conda activate(가상환경 활성화), git clone(외부 저장소에 있는거 복제 ), pip install -r(필수 패키지 일괄설치)
