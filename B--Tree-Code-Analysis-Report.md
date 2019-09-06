# B+ Tree Code Analysis Report

### 2017029807 성창호

### `main.c`

------

#### line 5 ~ 44

처음 B+ Tree를 실행키기 위해 `./main`을 입력하게 되면 `main.c`안에 있는 `main` 함수를 실행하게 된다. 만약 프로그램을 실행하면서 `main`함수의  `argc` 인자를 넣어주게 되면 이 값은 `order` 변수에 저장된다.  기본적으로 `order`변수는 4로 기본 값이 정해져 있다.  만약 `order`가 최소, 최대 범위를 벗어나면 에러를 출력하고 프로그램을 종료한다. 그리고 입력 파일이 존재한다면 입력 파일 안에 존재하는 숫자들을 `insert`함수를 이용하여 B+ Tree에 삽입한다. 그리고 중간에 보이는 `usage_1`, `usage_2`, `usage_3`함수는 경우에 따라 설명을 출력해주는 함수이다.

#### line 45 ~ 96

프로그램 실행 후, 입력하는 커맨드에 따라 switch case문을 통해 각 커맨드 동작을 나누었다. 각 커맨드와 실행되는 함수는 다음과 같다.

```
d(키 삭제) : delete, print_tree
i(키 삽입) : insert, print_tree
f(키 탐색) : find_and_print
p(경로 출력) : find_and_print
r(범위 탐색) : find_and_print_range
l(말단 노드 출력) : print_leaves
t(트리 출력) : print_tree
x(트리 삭제) : desrtoy_tree, print_tree
q(종료)
```

이 문서에서는 위의 커맨드들 중에서 '키 삽입'과 '키 삭제'만을 다룰 것이다. 





### `bpt.h`

------

`bpt.c`의 `insert`함수와 `delete`함수를 살펴보기 전에 In-memory B+ Tree의 node의 구조를 알아야한다. 이는 Disk-based B+ Tree를 구현할 때, node 구조를 page 구조에 맞게 변형해야 하는 부분이다.

#### line 44 ~ 46

```c
typdef struct record{
    int value;
} record;
```

현재의 B+ Tree는 key와 value가 쌍(pair)을 이루고 있는 것이 아니라, 같은 값을 가지기 때문에 데이터의 가장 기본 단위인 record 구조 안에는 value 변수만이 존재한다. 이는 Disk-based B+ Tree에서는 int형의 key와 string형(char*)의 value로 구성될 것이다.

#### line 76 ~ 83

```c
tydef struct node{
    void **pointers;
    int *keys;
    struct node *parent;
    bool is_leaf;
    int num_keys;
    struct node *next;
}
```

B+ Tree에서는 order가 주어지면, 각 node에서는 order-1개의 key와 order개의 자식 node pointer 또는 record pointer를 가질 수 있다. 이는 각각 `key`와 `pointers`에 저장된다. 또한 누군가의 자식 node일 경우 부모 node를 가리키는 pointer를 `parent`에 저장한다. 이와 더불어 오른쪽 형제 node가 존재할 경우 이를 `next`에 저장한다. `is_leaf`와 `num_keys`는 각각 말단 node 여부와 현재 node에 들어있는 key의 개수를 저장하는 변수이다.





### `bpt.c`

------

`bpt.c`는 B+ Tree에서 동작하는 함수들의 정의를 모아 놓았다. 각각의 함수는 `main.c`에서 부터 호출되는 흐름에 따라 설명할 것이다.



### Insertion

------

#### line 803 ~ 848

```c
node * insert( node * root, int key, int value );
```

`insert`함수는 node pointer의 root와 int형의 key와 value를 인자로 받아 B+ Tree의 말단 node로 삽입해준다.

Tree 내부에서는 key의 중복을 허용하지 않기 때문에, 만약 이미 Tree에 있는 key가 다시 한번 입력되었을 경우, 이를 예외 처리한다.

함수 인자로 받아온 `value`변수를 이용하여 `make_record`함수를 통해 만든 record를 record pointer 변수인 `pointer`에 저장한다. 이제 `pointer`를 이용하여 Tree에 record를 삽입한다. 이때 Tree에 있지 않은 key의 경우는 크게 2가지 경우, 세부적으로는 3가지 경우로 나누어 record를 삽입한다.

```
1. Tree가 아예 존재하지 않는 경우
2. Tree가 이미 존재하는 경우
	a. 말단 node에 record가 삽입될 공간이 남은 경우
    b. 말단 node에 삽입될 공간이 없어 split이 필요한 경우
```



##### 1. Tree가 아예 존재하지 않는 경우

Tree가 존재하지 않는 경우에는 `start_new_tree`함수를 통해 Tree를 생성하고 이를 `root`에 저장한다. 

##### line 784 ~ 793

```c
node * start_new_tree(int key, record * pointer);
```

Tree를 맨 처음 생성하면 root node부터 만들어지기 때문에, 인자로 받은 값들을 이용하여 root node를 생성한다. `make_leaf`함수와 `make_leaf`함수 안에 들어있는 `make_node`함수를 통해 node 구조를 구축한다. `root`의 `keys`와 `pointers` 배열의 0번지에 인자로 받은 값들을 넣는다. `pointers`배열의 맨 마지막과 부모 pointer는 `NULL`로 지정하고, key의 개수를 1 증가시킨다.

##### line 504 ~ 508, 477 ~ 499

```c
node * make_leaf(void);
node * make_node(void);
```

`make_leaf`함수는 함수명 그대로 말단 node를 생성하는 함수이다. `make_node`함수를 통해 node 구조를 구축한 뒤, 말단 node임을 결정하는 `is_leaf`를 true로 설정한다.

`make_node`함수는 node구조를 구축하고, 그 안에 있는 원소들을 동적 할당한다. 이때 B+ Tree 구조에서 각 node의 key의 최대 개수는 order-1개이고, 자식 node나 record를 가리키는 pointer는 key의 범위에 의해 order개 이므로, 이에 맞게 `keys`배열과 `pointers`배열을 할당한다. 나머지 변수들은 기본값으로 설정한다.



##### 2. Tree가 이미 존재하는 경우

B+ Tree에서 새로운 node가 삽입될 위치는 항상 말단 node이다. 이 위치를 찾기 위해서는 `find_leaf`함수를 통해 찾는다.

##### line 396 ~ 427

```c
node * find_leaf(node * root, int key, bool verbose);
```

`find_leaf`함수는 인자로 받은 `key`의 값이 들어갈 말단 node를 반환한다. root node에서 부터 시작하여 각 node의 `keys`배열을 linear하게 탐색하여 해당 자식 pointer로 이동한다. 만약 현재 node가 말단 노드라면 그 pointer를 반환한다.



`find_leaf`함수를 통해 삽입될 위치를 알았다면, 해당 node의 `keys`배열이 꽉 찼는지를 알아내어 경우를 나눈다.

##### a. 말단 node에 record가 삽입될 공간이 남은 경우

##### line 528 ~ 544

```c
node * insert_into_leaf(node * leaf, int key, record * pointer);
```

`insert_into_leaf`함수는 `insert`함수 내에서 record가 삽입될 node의 위치와 삽입할 record를 인자로 넘겨받아 적절한 위치에 삽입한다. 삽입 전에, `keys`배열의 값을 linear하게 탐색하면서 들어갈 위치를 찾는다. 그리고 삽입될 위치가 결정되면, 그 위치 다음에 있는 key와 pointer들을 한칸씩 이동한다. 이동이 완료되면 삽입할 record를 해당 위치에 삽입한다.



##### b. 말단 node에 삽입될 공간이 없어 split이 필요한 경우

##### line 552 ~ 617

```c
node * insert_into_leaf_after_splitting(node * root, node * leaf, int key, record * pointer);
```

B+ Tree에서 split은 말단 node에 삽입될 공간이 더 이상 없을 경우 일어나는 연산이다. split 연산 시, 새로운 node를 할당받아야 하므로 `new_leaf`를 선언하고, `temp_keys`, `temp_pointers` 등을 선언하여 split 연산 후의 기존 node의 원소들을 저장한다. `temp_keys`와 `temp_pointers`는 기존의 node 구조와는 달리 order개를 저장할 수 있도록 할당한다. 이는 기존 node에 있던 order-1개의 key와 삽입될 record의 개수의 합이기 때문이다. 

할당 후, split할 말단 node의 `keys`배열을 linear하게 탐색하면서, 삽입될 위치를 `insertion_index`에 저장하고, `temp_keys`와 `temp_pointers`의 `insertion_index` 위치에 삽입할 `key`와 record인 `pointer`를 저장한다. `insertion_index`를 기준으로 하여 위치 값이 작은 경우에는 현재 node의 `keys`와 `pointers`의 값들을 각각 `temp_keys`와 `temp_pointers`에 복사한다. 

복사 후에 현재 node인  `leaf`의 `num_keys`값을 0으로 만든다. 만약 현재 node가 담고 있던 key의 개수(order-1)가 짝수였다면 split 연산 후에도 기존의 node와 새로 생긴 node의 `num_key`의 값은 각각 [(order-1)/2]와 [(order-1)/2]+1이다. 개수가 홀수였다면 새로 삽입 시, 총 원소는 짝수 개이므로 각각 order/2만큼의 `num_key`값을 가질 것이다. 이 값을 `split`에 저장하고 for-loop를 통해 각각 `leaf`와 `new_leaf`에 `temp_poiner`의 값들을 복사한다. `leaf`의 `pointers`배열의 맨 마지막 칸은 자신의 형제 node를 가리키고 있는데, 이제 split 연산이 이루어지면서 새로 만들어진 `new_leaf`의 `pointers`의 맨 마지막 칸이 현재 node인 `leaf`의 형제 node를 가리키고, 기존의 `leaf`의 `pointers`배열의 맨 마지막 칸은 `new_leaf`를 가르켜야한다.

split된 두 node `leaf`와 `new_leaf`는 수용할 수 있는 key의 개수의 반만 차 있기 때문에 나머지는 NULL로 채워준다. 그리고 `new_leaf`의 부모 node는 `leaf`의 부모 node와 같으므로 처리해준다. 마지막으로 부모 node에 새로운 key를 삽입하기 위해 `new_key`의 첫번째 key를 `new_key`로 설정하고, `insert_into_parent`함수를 호출한다.

##### line 725 ~ 759

```c
node * insert_into_parent(node * root, node * left, int key, node * right);
```

`insert_into_parent`함수는 `left`의 부모 node에 새로운 key를 삽입하고 key보다 큰 key를 가지는 record를 가진 node `right`를 삽입하는 함수이다. `left`의 부모 node를 `parent`에 저장하고 `get_left_index`함수를 통해 `left`가 `parent` node에서 몇 번째에 위치하는지 알아낸 후, 다음과 같이 경우를 나눈다.

```
1) 부모 node가 없는 경우 (root node인 경우)
2) 부모 node가 존재하는 경우
	a) 부모 node에 삽입할 공간이 있는 경우
	b) 부모 node에 삽입할 공간이 없는 경우
```

##### 1) 부모 node가 없는 경우 (root  node인 경우)

##### line 766 ~ 777

```c
node * insert_into_new_root(node * left, int key, node * right);
```

`insert_into_new_root`함수는 split이 일어날 때, 부모 node가 없는 경우, 즉 split이 일어난 node가 root node일 때, root node를 만들고 그의 자식 node로 `left`와 `right`를 대입하고 `left`와 `right`의 부모를 root node로 설정한다.

##### 2) 부모 node가 존재하는 경우

##### a) 부모 node에 삽입할 공간이 있는 경우

##### line 624 ~ 636

```c
node * insert_into_node(node * root, node * n, int left_index, int key, node * right);
```

`insert_into_node`함수는 현재 node `n`에서 인자로 받은 `left_index`이후에 위치한 `keys`와 `pointers`배열 값들을 한칸씩 오른쪽으로 이동시키고 `right`을 `left_index`에 삽입한다. 이 함수는 split이 일어날 때, 부모 node에 삽입할 공간이 있을 경우 호출된다. 

##### b) 부모 node에 삽입할 공간이 없는 경우

##### line 643 ~ 718

```c
node * insert_into_node_after_splitting(node * root, node * old_node, int left_index, int key, node * right);
```

새로운 node가 삽입되어 split이 일어날 때, 부모 node에 새로운 key가 삽입되고, 이를 위해서는 부모 node에도 삽입될 공간이 필요하다. 하지만 공간이 부족하면 부모 node에서도 split이 일어난다. 이 함수의 인자 중 `left_index`는 다 차있는 부모 node의 `keys`배열 안에서 `right`의 key가 몇 번째에 위치해야 하는지를 저장하고 있다. 이를 이용하여 `temp_keys`배열과 `temp_pointers`배열을 부모 node에 해당하는 `old_node`와 삽입되는 node인 `right`를 합쳐 놓은 것으로 채우게 된다.

`split`에 현재 order를 기준으로 반으로 나눈 값을 저장하고, `temp_keys`와 `temp_pointers`를 `split`값을 기준으로 값을 비운 `old_node`와 `new_node`에 저장한다. 이때 for-loop를 실행한 후, 끝 칸의 pointer를 저장하는 것은, 형제 node의 pointer를 저장하는 것이다. 그리고 `old_node`는 인자로 넘어온 것을 `keys`배열과 `pointers`배열, `num_key`를 초기화하여 사용한 것으로 `parent`는 그대로 유지되지만, `new_node`는 `parent`가 정해지지 않았으므로 같은 부모 node를 두고 있는 `old_node`의 `parent`를 대입한다. 

마지막으로 split 되는 key 값을 저장한 `k_prime`과 split된 `old_node`와 `new_node`를 인자로 하여 `insert_into_parent`함수를 호출한다.



#### Summary (Insert)

`insert`함수가 호출될 때, 호출될 수 있는 함수들의 흐름들을 요약하면 다음과 같다. (`make_node`나 `make_leaf`는 생략한다)

```c
insert

1. Tree가 존재하지 않을 때 -> start_new_tree
2. Tree가 존재할 때 -> find_leaf
   a. 말단 node에 여유 공간이 존재할 때 -> insert_into_leaf
   b. 말단 node에 어유 공간이 존재하지 않을 때 -> insert_into_leaf_after_splitting, insert_into_parent
   	1) root node일 때 -> insert_into_new_root
   	2) root node가 아닐 때
   		a)부모 node에 여유 공간이 존재할 때 -> insert_into_node
   		b) 부모 node에 여유 공간이 존재하지 않을 때 -> insert_into_node_after_splitting
```



### Deletion

------

#### line 1201 ~ 1213

```c
node * delete(node * root, int key);
```

`delete`함수는 `key`를 이용하여 `find`함수를 통해 동일한 key값을 가지는 node pointer를 찾는다. 만약 `key_record`와 `key_leaf`가 둘다 NULL이 아닌 경우 `delete_entry`함수를 호출하여 해당 node를 삭제하고 `free(key_record)`를 통해 record를 해제한다.



#### line 1130 ~ 1195

```c
node * delete_entry(node * root, node * n, int key, void * pointer);
```

`delete_entry`함수는 Tree 내부에 삭제하려는 record의 key를 가지고 있는 node가 있으면 호출되어 해당 key를 삭제하는 함수이다. 내부의 `remove_entry_from_node`함수를 통해 삭제하려는 record의 key를 가지고 있는 node에서 해당 key를 삭제하고 그 node를 `n`에 저장한다. 그리고 다음과 같은 경우로 나누어져 조건에 맞지 않는 Tree 구조를 변경한다.

```
1. 삭제가 일어난 node가 root node인 경우
2. 삭제가 일어난 node가 root node가 아닌 경우
	a. 삭제가 일어난 node의 key의 개수가 최소 key의 개수 이상인 경우
	b. 삭제가 일어난 node의 key의 개수가 최소 key의 개수 미만인 경우
		1) 삭제가 일어난 node와 그의 형제 node의 key의 개수 합이 order 미만인 경우
		2) 삭제가 일어난 node와 그의 형제 node의 key의 개수 합이 order 이상인 경우
```



##### line 882 ~ 916

```c
node * remove_entry_from_node(node * n, int key, node * pointer);
```

`remove_entry_from_node`함수는 삭제가 일어나는 node `n`과 삭제될 record pointer인 `pointer`와 그 key인 `key`를 넘겨받아 삭제를 진행한다. while-loop를 이용하여 삭제할 record의 key와 같은 key를 가진 위치를 찾고 그 뒤에 존재하는 원소들을 앞으로 당긴다. 그러면 해당 node의 key의 개수가 하나 줄게 되므로 `n`의 `num_key`를 1 감소시킨다. 그리고 `num_key`보다 큰 위치를 가지는 pointer들은 NULL로 설정한다.



##### 1. 삭제가 일어난 node가 root node인 경우

##### line 919 ~ 954

```c
node * adjust_root(node * root);
```

`adjust_root`함수는 root node에서 삭제가 일어났을 때, 두 가지 경우로 나누어 root node를 재정비한다. 첫 번째는 삭제가 일어난 후의 root node가 비어있지 않을 때이며, 이 경우는 바로 root node를 반환한다. 만약 삭제가 일어난 root node가 비게 되면 다시 두 가지 경우로 나뉘게 된다. root node가 자식 node를 가지고 있으면, 자식 node들 중 가장 첫 번째를 새로운 root node로 설정해준다. 하지만  root node가 자식 node를 가지고 있지 않으면 전체 Tree가 비어있게 되므로 root node pointer를 NULL로 설정하고 반환한다. 그리고 이 함수 내에서 기존의 root node는 재정비 되어 `new_root`에 저장되므로 기존의 `root`는 해제한다.



##### 2. 삭제가 일어난 node가 root node가 아닌 경우

`min_keys`에 node `n`의 말단 node 여부에 따른 최소 key의 개수를 설정한다. 이는 대략 order의 반 정도의 값을 가진다.

##### a. 삭제가 일어난 node의 key의 개수가 최소 key의 개수 이상인 경우

이 경우는 B+ Tree 구조의 조건을 충족하므로 `delete_entry`함수를 종료한다.



##### b. 삭제가 일어난 node의 key의 개수가 최소 key의 개수 미만인 경우

이 경우는 부족한 key를 채우기 위해 merge나 redistribution이 일어나는데 왼쪽 형제 node의 key의 개수에 따라 연산 유무가 결정된다. 왼쪽 형제 node는 `get_neighbor_index`함수를 이용해서 그 위치를 가져와 `neighbor_index`에 저장한다. 만약 현재 node의 위치가 0일 경우 `neighbor_index`의 값은 -1이 된다. `neighbor`에는 왼쪽 형제 node가 들어가는데, 만약 현재 node가 맨 왼쪽 node일 경우는 오른쪽 형제 node인 `n->parent->pointers[1]`이 들어가게 된다. 그리고 부모 node에 연결된 현재 node pointer와 형제 node pointer 사이에 존재하는 key의 위치 값을 `k_prime_index`에 저장하고 그 key를 `k_prime`에 저장한다. `capacity`는 현재 node가 말단 node인지에 따른 최대 수용 key의 개수(order)이다.

#####  1) 삭제가 일어난 node와 그의 형제 node의 key의 개수 합이 order 미만인 경우

##### line 963 ~ 1044

```c
node * coalesce_nodes(node * root, node * n, node * neighbor int neighbor_index, int k_prime);
```

`coalesce_nodes`함수는 두 node를 merge하는 함수이다. merge 연산을 하기 때문에 두 node 중 하나는 해제된다. 

우선 인자인 `neighbor_index`가 -1인 경우에는 merge의 대상인 `n`과 `neighbor`의 위치가 바뀌어서 넘어왔음을 의미한다. 이는 `n`이 부모 node pointer 중에서 가장 왼쪽에 위치하기 때문이다. 그러므로 `n`과 `neighbor`를 교환해 준다.

merge 연산은 기본적으로 `n`과 `neighbor`의 key의 개수 합이 order 미만이기 때문에 `neighbor`의 key들의 집합 맨 뒤에 `n`의 key를 붙여도 무방하다. 그러므로 `n`원소들이 뒷붙여질 위치를 저장하는 `neighbor_insertion_index`를 `neighbor`의 key의 개수로 설정한다.

이제 merge를 현재 node가 말단 node인지에 따라 방법이 달라진다. 만약 현재 node `n`이 말단 node가 아닌 경우, `n`과 `neighbor`의 사이에 있는 key인 `k_prime`을 `neighbor->keys` 맨 뒤에 추가한다. 그리고 그 뒤에 `n`의 key들과 pointer들을 추가한다. 그리고 항상 node안에서 pointer의 개수는 key의 개수보다 하나 더 많으므로 `neighbor`의 마지막 pointer를 `n`의 마지막 pointer로 설정한다. 또한 같은 node 내에서는 동일한 부모 node를 가리키고 있어야하므로 for-loop를 통해 설정해준다.

만약 현재 node `n`이 말단 node일 경우는 `neighbor`의 key와 pointer 배열 뒤에 바로 `n`의 key와 pointer 배열의 원소들을 추가해준다. 그리고 아까와 마찬가지로 한 node에서 pointer의 개수는 key의 개수보다 항상 하나 더 많으므로 `neighbor`의 마지막 pointer를 `n`의 마지막 pointer로 설정한다.

merge 연산이 완료되면, 부모 node에서도 delete가 일어날 수 있으므로 `delete_entry`함수를 재귀적으로 호출해준다. 이때 인자로는 `n`의 부모 node와 `n`과 `neighbor`사이에 존재하는 key `k_prime`, 그리고 자식 node에 해당되는 `n`을 넘겨준다.



##### 2) 삭제가 일어난 node와 그의 형제 node의 key의 개수 합이 order 이상인 경우

##### line 1031 ~ 1100

```c
node * redistribute_nodes(node * root, node * n, node * neighbor int neighbor_index, int k_prime_index,int k_prime);
```

`redistribute_nodes`함수는 삭제가 일어난 node `n`과 그의 형제 node `neighbor` 사이에 merge 연산이 일어날 수 없을 때, `n`에 `neighbor`의 원소들을 이동시켜 재배치하는 함수이다. 

이 함수도 `neighbor_index`의 값에 따라 두 가지 경우로 나뉜다. 만약 `neighbor_index`의 값이 -1이 아닐 때, 즉 `n`의 왼쪽 형제 node가 `neighbor`일 경우, 모든 key와 pointer들을 한 칸씩 오른쪽으로 이동시킨다. 이때 `n`이 말단 node일 경우, `pointers`배열의 맨 마지막 칸은 쓰지 않기 때문에 바로 전에 있는 pointer를 가져온다. 모든 key와 pointer를 한 칸씩 오른쪽으로 이동한 뒤, 다시 두 가지 경우로 나뉜다. 만약 `n`이 말단 node가 아닐 경우, `neighbor`의 맨 뒤에 있는 pointer를 `n`의 `pointers`의 맨 앞에 넣어준다. 그리고 이 이동한 pointer는 부모 node가 원래 `neighbor`였으므로 이동한 후의 node인 `n`으로 부모 node를 변경해준다. 그리고 `n`의 첫 번째 key는 인자로 받아온 `k_prime`으로 설정해주고, 인자로 받아온 `k_prime_index`를 이용하여 부모 node의 `k_prime_index`번째 key를 `neighbor`의 맨 끝 key로 변경한다. 반면에 `n`이 말단 node일 경우는, 위와 마찬가지로 `neighbor`의 맨 뒤에 있는 pointer를 `n`의 `pointers`의 맨 앞에 넣어주고, `neighbor`의 맨 뒤에 있는 key도 같은 방식으로 해준다. 그리고 부모 node의 `k_prime_index`번째 key는 `n`의 첫 번째 key로 변경한다.

만약 `neighbor_index`의 값이 -1일 때, 즉 `n`이 가장 왼쪽에 위치한 node일 경우, `n`의 `keys`와 `pointers`배열 맨 뒤에 한 개의 key와 pointer를 붙여준다. 만약 `n`이 말단 node일 경우에는, `n`의 `keys`와 `pointers`배열 맨 뒤에 `neighbor`의 `keys`와 `pointers`의 맨 처음 원소를 붙여주고, 부모 node의 `k_prime_index`번째 key를 이동 후의 `neighbor`의 첫 번째 key로 설정한다. 반면에 `n`이 말단 node가 아닐 경우, `n`의 `keys`배열과 `pointers`배열 맨 뒤에 각각 `k_prime`과 `neighbor`의 첫 번째 pointer를 붙여준다. 그리고 `neighbor`에서 넘어온 pointer의 부모 node를 `neighbor`에서 `n`으로 바꾸어준다. 그리고 부모 node의 `k_prime_index`번째 key를  `neighbor`의 첫 번째 key로 설정한다. 그 후에 `neighbor`의 모든 key들과 pointer들을 왼쪽으로 한 칸씩 이동시킨다.

모든 redistribute가 완료 되었을 때, `n`의 key의 개수는 1 증가, `neighbor`의 key의 개수는 1 감소시킨다.



#### Summary (Deletion)

`delete`함수가 호출될 때, 호출될 수 있는 함수들의 흐름들을 요약하면 다음과 같다. 

```
delete -> delete_entry -> remove_entry_from_node
1. 삭제가 일어난 node가 root node인 경우 -> adjust_root
2. 삭제가 일어난 node가 root node가 아닌 경우
   a. 삭제가 일어난 node의 key의 개수가 최소 key의 개수 이상인 경우
   b. 삭제가 일어난 node의 key의 개수가 최소 key의 개수 미만인 경우
   		1) 삭제가 일어난 node와 그의 형제 node의 key의 개수 합이 order 미만인 경우 -> coalesce_nodes -> 재귀적으로 delete_entry 호출
   		2) 삭제가 일어난 node와 그의 형제 node의 key의 개수 합이 order 이상인 경우 -> redistribute_nodes
```



### Designs for Building Disk-based B+ Tree 

------

Disk-based B+Tree를 구현하기 위해서는 앞서 분석한 In-memory B+ Tree의 node structure를 활용해야한다. 두 가지 모두 기본적인 연산에 대한 structure modification은 동일하기 때문에, node structure와 record structure,  그리고 I/O만 변경하면 될 것이다. 

Disk-based B+ Tree는 각 node가 page로 이루어져 있다. page는 header page, free page, leaf page, internal page로 나뉜다. 모든 page들은 4096 byte의 크기를 가지고 있다.

header page는 DB file의 맨 처음에 위치하는 page로 free page의 위치(free page offset)와 root page의 위치(root page offset), 그리고 DB file에 있는 모든 페이지의 수를 저장하고 있다. 이는 각각 8 byte를 차지하며 `off_t`와  `long long` 자료형을 이용할 수 있고, 4072 bytes는 남겨두며 `char` 자료형을 이용할 수 있다. 간단하게 구조를 코드로 작성하면 다음과 같다.

```c
struct header_page{
    off_t free_page_offset;
    off_t root_page_offset;
    long long num_pages;
    char reserved[4072];
};
```



free page, leaf page, 그리고 internal page는 다르지만 일부 비슷한 구조를 가지고 있다. free page는 8 byte만을 할당하여 다음 free page의 위치(next free page offset)를 저장한다. leaf page는 128 byte의 page header와 page header 마지막에 오른쪽 형제 page의 위치(right sibling page offset)를 가지고 31개의 `long ong` 자료형의 key와 `char`자료형의 120 byte를 차지하는 value를 가진 record를 가진다. internal page는 leaf page와 마찬가지로 128 byte의 page header와 page header 마지각에 맨 왼쪽의 자식 page의 위치(left child page offset)을 가지고 248개의 `long long` 자료형의 key와 `off_t` 자료형의 자식 page의 위치를 가진 branch factor를 가진다.

page header는 128 byte를 차지하며, 부모 page의 위치(parent page offset)와 해당 page가 말단 page인지 확인하는 인자(is_leaf), 그리고 해당 page에 들어있는 key의 개수(number of keys)가 들어있다. 다음에 위치한 104 byte는 사용하지 않으며 마지막 8 byte는 위에 언급한 것과 같이 offset이 들어간다.

위의 3가지 종류의 page는 기본적으로 처음 8 byte은 다른 page의 위치를 가리키고 있다. 그리고 internal page와 leaf page는 공통적으로 page header와 3968 byte를 차지하는 31개의 record 또는 248개의 branch factor를 가진다. 그러므로 이 3가지 종류의 page는 공통적인 page 구조를 가져도 무방하다. 만약 사용하지 않는 것은 남겨두면 된다 간단하게 공통적인 page 구조를 코드로 작성하면 다음과 같다.

```c
struct page_header{
    off_t parent_page_offset;
    int is_leaf;
    int num_keys;
    char reserved[104];
    off_t po;
};

struct record{
    long long key;
    char value[120];
};

struct branch_factor{
    long long key;
    off_t child_page_offset;
};

struct page_struct{
    struct page_header;
    union{
        struct branch_factor entries[248];
        struct record records[31];
    }
};
```



위의 page들을 이용하여 Disk-based B+ Tree를 구현하기 위해서는 node structure를 page structure로 바꾸어준다. 즉, 코드의 node 자료형을 page로 바꾸어준다. 코드 상에서 기본적인 B+ Tree 연산은 struct pointer로 진행되므로 변경할 필요는 없다.



### Designs for Applying a Delayed Merge to B+ Tree

------

delete 연산에서 node 안에 있는 key의 개수가 order의 반 이하로 존재할 경우 merge가 일어난다. 하지만 이 merge가 전체적인 B+ Tree의 성능을 낮출 수 있다. 그렇기 때문에 이를 개선하기 위해서는 최대한 B+ Tree의 구조적인 변화가 없어야 한다. 그래서 delete가 일어날 때 merge를 수행하지 않고 최대한 해당 node에 있는 key를 삭제한 다음 모든 key가 삭제되어 비어있을 때, 해당 node 자체를 삭제하는 것을 Delayed Merge라 한다.

Delayed Merge를 구현하기 위해서는 `delete_entry_from_node`함수에서 `coalesce_nodes`함수와 `redistribute_nodes`함수를 삭제하거나 수정하여 최대한 key의 이동이 일어나지 않게 설계한다.