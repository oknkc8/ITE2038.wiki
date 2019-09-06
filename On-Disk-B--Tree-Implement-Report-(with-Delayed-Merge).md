# On-Disk B+ Tree Implement Report (with Delayed Merge)

### 2017029807 성창호



### `page_structure.h`

------

On-Disk B+ Tree를 구현하기 위해서는 기존의 In-Memory B+ Tree의 node 자료구조를 바꾸어 주어야 한다. On-Disk B+ Tree는 page 단위로 구성되며, page는 header page, free page, leaf page, internal page로 나뉜다. 모든 page들은 4096 byte의 크기를 가지고 있다. 

header page는 DB file의 맨 처음에 위치하는 page로 free page의 번호(free page offset number)와 root page의 번호(root page offset number), 그리고 DB file에 있는 모든 페이지의 수를 저장하고 있다. 이는 각각 8 byte를 차지하며 `pagenum_t` 자료형을 사용하였다. 나머지 4072 bytes는 남겨두며 `char` 자료형을 이용할 수 있다. header page의 구조는 다음과 같다.

```c
typedef struct header_page_t{
    pagenum_t free_page_offset_num;			// pagenum_t = uint64_t
    pagenum_t root_page_offset_num;
    int64_t num_pages;
    char reserved[4072];
} header_page_t;
```

free page, leaf page, 그리고 internal page는 다르지만 일부 비슷한 구조를 가지고 있다. free page는 8 byte만을 할당하여 다음 free page의 번호(next free page offset number)를 저장한다. leaf page는 128 byte의 page header와 page header 마지막에 오른쪽 형제 page의 번호(right sibling page offset number)를 가지고 31개의 `long ong` 자료형의 key와 `char`자료형의 120 byte를 차지하는 value를 가진 record를 가진다. internal page는 leaf page와 마찬가지로 128 byte의 page header와 page header 마지각에 맨 왼쪽의 자식 page의 번호(left child page offset number)을 가지고 248개의 `long long` 자료형의 key와 `pagenum_t` 자료형의 자식 page의 번호를 가진 branch factor를 가진다.

page header는 128 byte를 차지하며, 부모 page의 번호(parent page offset number)와 해당 page가 말단 page인지 확인하는 인자(is_leaf), 그리고 해당 page에 들어있는 key의 개수(number of keys)가 들어있다. 다음에 위치한 104 byte는 사용하지 않으며 마지막 8 byte는 위에 언급한 것과 같이 연결된 page의 번호가 들어간다.

위의 3가지 종류의 page는 기본적으로 처음 8 byte은 다른 page의 위치를 가리키고 있다. 그리고 internal page와 leaf page는 공통적으로 page header와 3968 byte를 차지하는 31개의 record 또는 248개의 branch factor를 가진다. 그러므로 이 3가지 종류의 page는 공통적인 page 구조를 가져도 무방하다. 만약 사용하지 않는 것은 남겨두면 된다 간단하게 공통적인 page 구조를 코드로 작성하면 다음과 같다.

```c
typedef struct record_t{
    int64_t key;
    char value[120];
} record_t;

typedef struct branch_factor_t{
    int64_t key;
    pagenum_t child_page_offset_num;
} branch_factor_t;

typedef struct page_t{
	pagenum_t parent_page_offset_num;	
			// if parent_page_offset_num is 0, this page is root
    int is_leaf;
    int num_keys;
    char reserved[104];
    pagenum_t pointer_num;
    union{
        branch_factor_t entries[248];
        record_t records[31];
    };
} page_t;
```





### `file_manager.c`

------

`file_manager.c`는 On-Disk B+ Tree를 구현 시 file read/write 연산을 수행하기 위해 필요한 함수들이 존재한다. 함수들은 다음과 같다.

```c
1. int open_db(char * pathname);
2. pagenum_t file_alloc_page();
3. void file_free_page(pagenum_t pagenum);
4. void file_read_page(pagenum_t pagenum, page_t * dest);
5. void file_write_page(pagenum_t pagenum, const page_t * src);
```

`open_db` 함수는 `pathname`이라는 문자열을 인자로 받아와 해당 file이 존재하지 않을 경우 생성하고, 존재할 경우 그 file을 여는 함수이다. file을 열 때는 `open` 함수를 통해 열고, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_SYNC` 옵션을 사용하여 읽기와 쓰기 모두가 가능하게 하고, 없으면 생성하며, 쓰기 시 이전 내용이 사라지지 않게 하고, 쓰기 도중 프로그램이 종료가 되도 변경 내용이 적용되게 하였다. `open` 함수 실행 후, 만약 file이 존재하지 않을 경우, 전역 변수로 선언되어 있는 `header_page`의 `num_pages`를 1로 초기화 해준다. file이 존재할 경우는, file의 처음부터 4KB만큼 존재하는 header page를 읽어들이고, `header_page`의 `root_page_offset_num`이 0이 아닐 경우, 4KB부터 8KB에 위치하는 root page를 읽어들인다.

`file_alloc_page` 함수는 free page list에 있는 page 중 하나를 목적이 있는 page로 사용하는 것이다. free page가 list 형태로 존재하므로 list의 맨 앞 free page의 번호, 즉 header page가 가리키고 있는 free page offset number(`header_page->free_page_offset_num`)를 리턴해준다.

`file_free_page` 함수는 인자로 받은 `pagenum`을 번호로 가지는 page를 free page list에 추가해준다. free page list에 추가해줄 때는 header page의 free page offset number가 새로운 free page를 가리키게 하고 새로운 free page는 원래 free page list의 맨 처음 page 번호를 가리키게 한다.

`file_read_page`함수와 `file_write_page`함수는 각각 `pread`, `pwrite`함수를 이용하여 DB file에 읽기와 쓰기를 진행한다. 인자로 받아온 `pagenum`과 `page_t`포인터 변수의 내용을 (`pagenum` * 4096)의 위치(offset)에 기록하거나 읽게 된다.





### `bpt.c`

------

On-Disk B+ Tree를 구현하기 위해서는 In-Memory B+ Tree와 다르게 page의 정보가 변경되면 해당 page의 번호를 이용하여 변경 내용을 file에 적용해야 한다. 이때마다 `file_write_page` 함수를 통해서 file에 변경 내용을 적용시킨다. 이렇게 되면 page의 변경 내용이 바로 적용되므로  header page와 root page를 제외하고는 `page_t`포인터를 통해 메모리 상에 page를 가지고 있을 필요성이 없어지게 된다. 즉, page를 이용, 변경할 때만 `file_read_page`함수를 통해 읽어들이고 나중에 `free`하는 방식으로 코드를 변경해주었다. 



#### Insert

insert 연산은 기존의 B+ Tree 코드에서 크게 변경된 부분은 없다. 하지만 In-Memory에서 On-Disk 방식으로 변경된만큼 file에 읽고 쓰는 함수들을 추가해주었고, page의 내용을 갱신을 할 때는 해당 page가 leaf page인지, internal page인지 구분하여 갱신해주었다. leaf page의 경우는 31개의 record를 가지고 있고, 하나의 record는 8byte의 정수형 변수의 key와, 120byte의 문자열 value로 이루어져 있기 때문에, 값을 복사 시 문자열 함수인 `strcpy`함수를 이용하여 값을 복사해 주었다. 

그리고 `insert_into_parent`함수는 기존의 코드와는 달리 왼쪽 page의 번호와 오른쪽 page의 번호를 포인터를 통해 인자를 받았다. 이는 `insert_into_parent`를 호출한 함수 내에서 함수 호출 시 왼쪽 page와 오른쪽 page가 변경되었을 경우 호출 후 변경 사항을 적용하기 위해서 `pagenum_t` 포인터를 사용하였다.



#### Delete

delete연산은 기존의 B+ Tree와 다르게 Delayed Merge를 적용하여 구현하였다. Delayed Merge는 기존의 merge연산과 다르게 page(node) 안에 존재하는 key의 개수가 0이 될 때까지 merge를 진행하지 않고, page 안에 존재하는 key의 개수가 0이 될 때 page를 free page list에 추가하는 방법이다. Delayed Merge는 `delete_entry`함수 내에서 적용할 수 있다. 

`delete_entry`함수는 기존 코드와 다르게 현재 page인 `n`의 `num_keys`가 0 초과일 때와 아닐 때로 나누어 진행한다. 우선 `n->num_keys`가 0 초과일 때는 Delayed Merge에 의해 merge를 진행할 필요가 없다. 하지만 현재 page인 `n`이 root page인지는 확인해야 한다. 이때 `adjust_root`함수를 호출한다.

`adjust_root`함수는 delete연산이 진행된 page가 root page이면서, 현재 root page의 key의 개수가 0일 때, 즉 root page가 비었을 때 실행되는 함수이다. root page가 비게 된다는 것은 현재 남은 자식 page는 `root_page->pointer_num`을 번호로 가지는 page뿐이라는 것이다. 본 코드에서는 `new_root`라는 page를 통해 root page와  `root_page->pointer_num`을 번호로 가지는 page를 바꾸어주고 해당 page를 root page로 만들어준다.

다시 `delete_entry`로 돌아와서 만약 `n`이 root page가 아닐 경우에는 바로 함수를 종료해주면 된다.

하지만 `n->num_keys`가 0일 때는 Delayed Merge에 의해 재배치(redistribution)과 합병(merge)을 진행한다. 본 코드에서는 `n`의 왼쪽(또는 오른쪽) 형제 page인 `neighbor`의 key의 개수와 `n`의 key의 개수의 합이 order-1일 때 redistribution을 진행하고, 아닐 때는 merge를 진행하도록 하였다. 

redistribution을 진행하는 조건은 형제 page인 `neighbor`가 꽉 차있을 때와 동치이다. 이는 redistribution을 하지 않고 merge를 했을 경우, 부모 page에서 key을 가져와 형제 page와 merge를 했을 때, key의 개수가 order 이상이 되어버릴 가능성이 있기 때문에, `neighbor`의 key의 개수가 꽉 차보이면 현재 page `n`에 한 개의 key를 넘겨주어 후에 order를 위반할 가능성을 배제해 준다. 이 연산은 `redistribute_nodes`함수에서 진행한다.

merge는 redistribution으로도 버틸 수 없는 상황이 초래했을 때, 현재 page `n`을 free page list에 추가하면서 자식 page들을 `neighbor`의 자식 page으로 만들어주는 연산이다. 기본적인 merge 연산의 동작은 기존의 merge 연산 코드와 비슷하다.  이 연산은 `coalesce_nodes`함수에서 진행한다.

