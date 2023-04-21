
---

<details><summary>response 커스텀</summary>


<p>

기본적인 커스텀입니다
이렇게 하면  스웨거에 메소드의 이름과 설명 , 각각 에러코드를 임의로 설정 가능합니다
![image](https://user-images.githubusercontent.com/117059721/232327870-928c6a86-39bd-47f2-8b0c-adb86dcdbf8f.png)

적용 후

![image](https://user-images.githubusercontent.com/117059721/232328143-069e8370-d592-47c4-b03b-fc14e2c01ddc.png)

![image](https://user-images.githubusercontent.com/117059721/232328158-1aa5fa64-3d6b-4eda-86c7-e4b201f91428.png)

</p>
</details> 


<details><summary>스키마적용</summary>
<p>
반환되는 값이 뭔지 좀 더 상세하게 적는 것 입니다.  
<br>
<br>
적용전  
<br>
<br>


![image](https://user-images.githubusercontent.com/117059721/232330468-66823cc4-bb7e-4b1b-adea-f5bfd130c7bc.png)


@Schema 적용
> 해당하는 dto나 반환값에 달아주면 됩니다.

```java
    @Getter
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    @Schema(description = "게시글 조회시 반환 dto")
    public static class Result<T> {
        @Schema(description = "페이지 번호", example = "2")
        private int page;
        @Schema(description = "총 가지고온 게시글의 수", example = "6")
        private int totalCount;

        @Schema(description = "한페이지에 표현할 게시글 수 ", example = "3")
        private int countPage;
        @Schema(description = "총 만들어진 페이지 수  ", example = "2")
        private int totalPage;

        @Schema(description = "게시글 ", example = "{제목,작성일자,내용,댓글,대댓글..등}")
        private T data;

        public Result(int page, int totalCount, int countPage, int totalPage, T data) {
            this.page = page;
            this.totalCount = totalCount;
            this.countPage = countPage;
            this.totalPage = totalPage;
            this.data = data;
        }
    }
```
<br>
<br>
적용 후 

![image](https://user-images.githubusercontent.com/117059721/232330347-12206741-f4ea-443f-b026-842a2a556ff8.png)
![image](https://user-images.githubusercontent.com/117059721/232330413-49a4e0ff-7f37-4b82-8051-f699723ed530.png)

</p>
</details> 

---
>사용법

1. 
![image](https://user-images.githubusercontent.com/117059721/233586800-7587bf46-6b37-4f6d-af1e-4ecf62e546d5.png)
  
2. 
![image](https://user-images.githubusercontent.com/117059721/233586916-9862b487-6242-47b1-8d75-83b250226d34.png)
  
3. 
![image](https://user-images.githubusercontent.com/117059721/233586965-a31fbcc6-a91c-4ee5-9eb6-6e02ec81f41f.png)
  
4. 
![image](https://user-images.githubusercontent.com/117059721/233587036-bfb3fb84-c9cb-4fd9-b447-0765052762e1.png)

