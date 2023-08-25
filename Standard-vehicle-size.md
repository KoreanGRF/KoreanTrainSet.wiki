## Standard size
### Standard template
2023년 6월부터 만들어지는 신규 차량은 반드시 아래의 표준 그래픽 스프라이트 규격을 지켜야 합니다.  
It should be follow this standard sprite size below for new vehicles from June, 2023.  
![Vehicle Size](https://github.com/KoreanGRF/KoreanTrainSet/assets/10726524/5c04abb3-6e23-4b79-bc22-88fd17754405)  
  
### Standard template for long-nose head/tail car
만약 차량의 전/후두부가 긴 경우 (a.k.a. 주둥이), 아래의 규격을 사용할 수 있습니다. 하지만 가능하다면 표준 규격을 사용하십시오.  
If a vehicle has a long head/tails (a.k.a. long-nose), you may use the size below. But use the standard size as much as possible.  
![Vehicle Size (long)](https://user-images.githubusercontent.com/77984422/255842378-6faa1b70-cf00-44af-a4d0-5737566cb50a.png)  
  
### Positions of tail car
동차의 후미 차량 스프라이트는 `dual_head: 1`이 적용되어 자동으로 뒤집히므로, 전두부와 같은 방향을 바라보도록 제작되어야 합니다.  
단, 위치는 반대 방향의 상태를 유지해야 합니다.  
The tail car sprite of multiple-unit train will automatically flip with `dual_head: 1` and should be designed to face the same direction as the head car.  
However, the position must remain in the opposite direction.  
![position](https://github.com/KoreanGRF/KoreanTrainSet/assets/77984422/96fb4414-508a-406a-b1d6-405f1f5b7e3c) 
  
이 표준 규격에 대한 정보는 [#369](https://github.com/KoreanGRF/KoreanTrainSet/issues/369) 이슈를 참고하십시오.  
See [#369](https://github.com/KoreanGRF/KoreanTrainSet/issues/369) for this standard sizes.

## Legacy size
아래의 스프라이트 규격은 더이상 쓰이지 않습니다.  
The size below is no longer used.  
![Vehicle size (legacy)](https://camo.githubusercontent.com/536b45fa0d16796a836ac5a1798c721d60a5b077424cdf662744b163d04a2fcc/687474703a2f2f7777772e74746470617463682e64652f67726673706563732f696d672f54544425323073697a65732e706e67)

## Positions of each chroma key sprites
![template](https://github.com/KoreanGRF/KoreanTrainSet/assets/77984422/89cddd79-c0b6-4ff5-8e7c-b6f178c2bbe0)

### Horizontal position
각 스프라이트의 시작 부분은 왼쪽에서부터 다음 위치에 있어야 합니다.  
Start position of each chroma key sprites must be positioned from the left side at  
| 0 ~ 70px | 80px | 100px | 130px | 170px | 200px | 220px | 250px | 290px |
|----------|------|-------|-------|-------|-------|-------|-------|-------|
| 구매목록 (purchase image) | ⬆ | ↗ | ➡ | ↘ | ⬇ | ↙ | ⬅ | ↖ |

### Vertical position
각 스프라이트의 시작 부분은 위쪽에서부터 30의 배수 위치에 있어야 합니다.  
Start position of each chroma key sprites must be positioned from the upside at multiples of 30.
