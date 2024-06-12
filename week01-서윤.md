## Java Stream 소개와 주요 개념



### 1. Java Stream이란?

Java Stream은 Java 8에서 도입된 기능으로, 데이터 소스를 일관된 방식으로 처리할 수 있는 도구입니다. 스트림은 컬렉션, 배열, 또는 I/O 채널과 같은 데이터 소스에서 연속된 요소를 처리하기 위한 추상화된 인터페이스를 제공합니다. 이는 데이터의 필터링, 매핑, 그리고 집계와 같은 연산을 일관되고 효율적인 방식으로 수행할 수 있게 합니다.



- **스트림은 데이터를 저장하지 않음**: 스트림은 데이터를 저장하는 것이 아니라, 데이터를 처리하는 데 중점을 둡니다.

- **함수형 프로그래밍 스타일**: 스트림 API는 함수형 프로그래밍 스타일을 채택하여, 코드의 가독성을 높이고, 보다 직관적인 데이터 처리 코드를 작성할 수 있게 해줍니다.

- **지연 평가**: 스트림의 연산은 필요할 때만 실행됩니다. 스트림은 최종 연산이 호출될 때까지 실제로 데이터 처리를 수행하지 않으므로, 성능 향상과 자원 절약이 가능합니다.

  - 데이터 처리 연산을 정의해두고, 실제 데이터 처리는 필요할 때까지 연기하는 개념입니다. 스트림의 중간 연산은 데이터 처리를 지연시키고, 최종 연산이 호출될 때만 비로소 실제 연산을 수행하는 형태로 동작합니다.

  - 성능을 최적화하는 데 중요한 역할을 합니다. 지연 평가는 함수형 프로그래밍에서 자주 사용되는 개념으로, Java 스트림은 이 개념을 도입하여 데이터 처리의 효율성을 높이고 있습니다.

    > #### 지연 평가의 주요 특징
    >
    > 1. **연산 정의와 실행의 분리**:
    >    - 스트림의 중간 연산(`filter`, `map`, `sorted` 등)은 실제로 데이터를 처리하지 않고, 어떤 연산을 수행할지 정의만 합니다. 이 연산들은 새로운 스트림을 반환하지만, 데이터는 처리되지 않습니다.
    >    - 최종 연산(`forEach`, `collect`, `reduce` 등)이 호출될 때, 비로소 모든 연산이 합쳐져서 한꺼번에 실행됩니다.
    > 2. **필요한 데이터만 처리**:
    >    - 지연 평가는 데이터를 실제로 사용할 때만 처리하므로, 필요한 데이터만 선택적으로 처리할 수 있습니다. 이는 메모리 사용량을 줄이고, 성능을 개선합니다.
    > 3. **불필요한 연산 회피**:
    >    - 스트림 파이프라인의 모든 연산이 결합된 후에 실행되므로, 중간 연산에서 필터링된 요소는 이후의 연산을 거치지 않습니다. 이를 통해 불필요한 연산을 피할 수 있습니다.
    >
    > 
    >
    > #### 지연 평가의 예시
    >
    > ```java
    > List<String> names = Arrays.asList("John", "Paul", "George", "Ringo");
    > 
    > // 중간 연산은 지연 평가됨
    > Stream<String> filteredNames = names.stream()
    >                                     .filter(name -> {
    >                                         System.out.println("Filtering: " + name);
    >                                         return name.startsWith("J");
    >                                     })
    >                                     .map(name -> {
    >                                         System.out.println("Mapping: " + name);
    >                                         return name.toUpperCase();
    >                                     });
    > 
    > // 최종 연산이 호출될 때만 연산이 실행됨
    > List<String> result = filteredNames.collect(Collectors.toList());
    > System.out.println(result);
    > ```
    >
    > - 출력:
    >
    >   ```java
    >   Filtering: John
    >   Mapping: John
    >   Filtering: Paul
    >   Filtering: George
    >   Filtering: Ringo
    >   [JOHN]
    >   ```
    >
    > 위 예제에서는 `filter`와 `map` 연산이 중간 연산으로 정의됩니다. 이 연산들은 실제 데이터 처리 없이 연산이 어떻게 이루어질지 정의만 합니다. `collect` 최종 연산이 호출될 때 모든 연산이 실행되며, 결과를 출력합니다.
    >
    > 
    >
    > #### 지연 평가를 사용하는 이유와 이점
    >
    > 1. **성능 최적화**:
    >    - 데이터의 일부분만 필요할 때, 전체 데이터를 처리하는 대신 필요한 데이터만 처리하여 성능을 최적화할 수 있습니다.
    >    - 예를 들어, 첫 번째 짝수를 찾는 연산을 할 때 모든 데이터를 검사할 필요가 없으며, 조건을 만족하는 요소를 찾는 즉시 처리를 종료할 수 있습니다.
    > 2. **메모리 효율성**:
    >    - 지연 평가는 대용량 데이터를 처리할 때 메모리 사용을 최소화할 수 있습니다. 필요한 데이터만 메모리에 로드하고 처리하기 때문에 메모리 사용량을 줄일 수 있습니다.
    > 3. **효율적인 데이터 변환**:
    >    - 데이터 변환이 여러 단계로 이루어질 때, 중간 연산의 결과를 즉시 사용하지 않고 필요할 때만 평가함으로써 중간 결과를 저장할 필요 없이 효율적으로 변환할 수 있습니다.
    >
    > 
    >
    > #### 구체적인 사용 상황 예시
    >
    > #### 1. 대규모 파일 처리
    >
    > 대규모 로그 파일에서 오류 메시지만 필터링하여 처리하는 상황 예시
    >
    > ```java
    > Stream<String> lines = Files.lines(Paths.get("large-log-file.txt"));
    > 
    > List<String> errorLines = lines.filter(line -> line.contains("ERROR"))
    >                                .map(line -> line.substring(line.indexOf("ERROR")))
    >                                .collect(Collectors.toList());
    > ```
    >
    > - 로그 파일이 매우 크기 때문에, 파일의 모든 라인을 메모리에 로드하는 것은 비효율적이므로 지연 평가를 통해 필요한 라인만 처리하여 메모리 사용을 최소화
    >
    > 
    >
    > #### 2. 조건에 맞는 첫 번째 요소 찾기
    >
    > 숫자 리스트에서 첫 번째 짝수를 찾는 상황 예시
    >
    > ```java
    > List<Integer> numbers = Arrays.asList(1, 3, 5, 6, 7, 8);
    > 
    > Optional<Integer> firstEvenNumber = numbers.stream()
    >                                            .filter(num -> num % 2 == 0)
    >                                            .findFirst();
    > 
    > System.out.println(firstEvenNumber.orElse(null)); // 6
    > ```
    >
    > - 첫 번째 짝수를 찾는 데 나머지 요소를 모두 검사할 필요가 없음, 조건에 맞는 요소를 찾는 즉시 연산을 종료하므로 불필요한 연산을 피할 수 있다.
    >
    > 
    >
    > #### 3. 무한 스트림 생성과 사용
    >
    > 무한 스트림을 생성하여 10개의 짝수를 찾는 예시
    >
    > ```java
    > Stream<Integer> infiniteNumbers = Stream.iterate(0, n -> n + 2);
    > 
    > List<Integer> firstTenEvenNumbers = infiniteNumbers
    >     .limit(10)
    >     .collect(Collectors.toList());
    > 
    > System.out.println(firstTenEvenNumbers); // [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
    > ```
    >
    > - 무한 스트림에서 필요한 만큼의 데이터만 처리하여 메모리와 성능을 효율적으로 사용할 수 있습니다. 무한한 데이터를 모두 처리하는 것은 불가능하기 때문에, 지연 평가를 통해 필요한 데이터만 처리할 수 있다.





### 2. 스트림의 주요 개념

- **스트림의 생성**: 스트림은 컬렉션, 배열, 또는 I/O 채널 등 다양한 데이터 소스로부터 생성될 수 있습니다.

  ```java
  List<String> items = Arrays.asList("apple", "banana", "cherry");
  Stream<String> stream = items.stream();
  ```

- **중간 연산**: 중간 연산은 스트림을 변환하고 필터링하며, 새로운 스트림을 반환합니다. 예로는 `map`, `filter`, `sorted` 등이 있습니다. 중간 연산은 지연 평가됩니다.

  ```java
  Stream<String> filteredStream = stream.filter(item -> item.startsWith("a"));
  ```

- **최종 연산**: 최종 연산은 스트림의 연산을 마무리하고 결과를 반환합니다. 예로는 `forEach`, `collect`, `reduce` 등이 있습니다. 최종 연산을 수행하면 스트림은 더 이상 사용할 수 없습니다.

  ```java
  List<String> result = filteredStream.collect(Collectors.toList());
  ```

  > ### 1. `forEach`
  >
  > `forEach`는 스트림의 각 요소에 대해 주어진 동작을 수행하는 최종 연산입니다. 스트림의 모든 요소를 처리하지만 결과를 반환하지 않습니다. 주로 요소를 순회하면서 부수적인 작업(예: 출력, 로깅)을 수행할 때 사용됩니다.
  >
  > #### 사용 상황
  >
  > - **출력**: 스트림의 모든 요소를 화면에 출력하고자 할 때.
  > - **로깅**: 스트림의 요소를 순회하면서 로그를 기록하고자 할 때.
  > - **부수 효과**: 특정 동작을 수행하여 결과를 저장하거나 외부 자원을 수정하고자 할 때.
  >
  > #### 예시
  >
  > ```java
  > List<String> names = Arrays.asList("John", "Paul", "George", "Ringo");
  > 
  > // 스트림의 각 요소를 출력
  > names.stream().forEach(System.out::println);
  > ```
  >
  > - **설명**: `forEach(System.out::println)`는 스트림의 각 요소에 대해 `System.out.println` 메서드를 호출하여 이름을 출력합니다.
  >
  > #### 장단점
  >
  > - **장점**: 사용법이 간단하며, 부수적인 작업을 수행하는 데 적합합니다.
  > - **단점**: 요소를 소비하므로 스트림은 이후에 재사용할 수 없습니다. 또한, 병렬 스트림에서는 요소의 처리 순서가 보장되지 않습니다.
  >
  > 
  >
  > ### 2. `collect`
  >
  > `collect`는 스트림의 요소를 수집하여 지정된 결과 컨테이너로 반환하는 최종 연산입니다. 보통 리스트, 셋, 맵 등의 컬렉션으로 결과를 수집하거나, 특정 형식의 결과를 생성할 때 사용됩니다.
  >
  > #### 사용 상황
  >
  > - **컬렉션 변환**: 스트림의 요소를 리스트, 셋 등의 컬렉션으로 변환하고자 할 때.
  > - **그룹화 및 집계**: 스트림의 요소를 특정 기준에 따라 그룹화하거나 집계할 때.
  > - **커스텀 결과 생성**: 스트림의 요소를 특정 형식의 객체로 수집하고자 할 때.
  >
  > #### 예시
  >
  > ```java
  > List<String> names = Arrays.asList("John", "Paul", "George", "Ringo");
  > 
  > // 스트림의 요소를 리스트로 수집
  > List<String> result = names.stream()
  >                            .filter(name -> name.startsWith("J"))
  >                            .collect(Collectors.toList());
  > System.out.println(result); // [John]
  > ```
  >
  > - **설명**: `collect(Collectors.toList())`는 스트림의 요소 중 'J'로 시작하는 이름을 리스트로 수집합니다.
  >
  > #### 장단점
  >
  > - **장점**: 다양한 결과를 수집할 수 있는 강력한 기능을 제공합니다. 컬렉션뿐만 아니라 다양한 형식으로 결과를 수집할 수 있습니다.
  > - **단점**: 구성이 복잡할 수 있으며, 대규모 데이터 집합에서는 메모리 사용량이 증가할 수 있습니다.
  >
  > 
  >
  > ### 3. `reduce`
  >
  > `reduce`는 스트림의 요소를 하나의 값으로 축소하는 최종 연산입니다. 연산을 통해 스트림의 모든 요소를 누적하여 단일 결과를 반환합니다. 주로 합계, 곱셈, 연결 등 집계 연산에 사용됩니다.
  >
  > #### 사용 상황
  >
  > - **합계**: 스트림의 숫자 요소의 합계를 계산할 때.
  > - **곱셈**: 스트림의 숫자 요소의 곱을 계산할 때.
  > - **문자열 연결**: 스트림의 문자열 요소를 하나의 문자열로 연결할 때.
  >
  > #### 예시
  >
  > ```java
  > List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
  > 
  > // 스트림의 요소를 합계로 축소
  > int sum = numbers.stream().reduce(0, Integer::sum);
  > System.out.println(sum); // 15
  > ```
  >
  > - **설명**: `reduce(0, Integer::sum)`는 스트림의 요소를 모두 합산하여 합계를 반환합니다. 초기값 `0`과 누적함수 `Integer::sum`을 사용하여 스트림의 모든 요소를 더합니다.
  >
  > #### 장단점
  >
  > - **장점**: 데이터 축소 작업에 강력한 기능을 제공합니다. 병렬 처리 시에도 효율적으로 작동할 수 있습니다.
  > - **단점**: 복잡한 집계 연산을 구성하기 어려울 수 있으며, 초기값과 누적함수의 선택이 중요합니다. 잘못된 초기값이나 누적함수를 사용하면 결과가 예상과 다를 수 있습니다.
  >
  > ### 결론
  >
  > - **`forEach`**: 각 요소를 반복적으로 처리하여 부수적인 작업을 수행할 때 사용됩니다. 결과를 반환하지 않으므로 단순한 출력이나 로깅에 적합합니다.
  > - **`collect`**: 스트림의 요소를 수집하여 결과를 컬렉션이나 특정 형식으로 반환할 때 사용됩니다. 결과를 리스트, 셋 등으로 변환하거나, 그룹화와 같은 복잡한 집계 연산을 수행할 때 유용합니다.
  > - **`reduce`**: 스트림의 요소를 하나의 값으로 축소하여 집계할 때 사용됩니다. 합계, 곱셈, 문자열 연결 등과 같은 작업에 적합합니다.
  >
  > ​	



- **지연 평가**: 중간 연산은 실제 데이터 처리를 수행하지 않고, 최종 연산이 호출될 때까지 연산의 정의를 기록만 합니다. 이로 인해 필요하지 않은 데이터 처리를 줄일 수 있어 성능을 최적화할 수 있습니다.

- **파이프라인**: 스트림 연산은 스트림 파이프라인으로 구성됩니다. 이는 데이터의 흐름을 따라 연산을 연결하여 수행합니다.

  ```java
  List<String> result = items.stream()
                              .filter(item -> item.startsWith("a"))
                              .sorted()
                              .collect(Collectors.toList());
  ```

- **불변성**: 스트림 연산은 기존 데이터를 변경하지 않으며, 원본 데이터 소스의 상태를 변경하지 않습니다. 이는 함수형 프로그래밍의 불변성 원칙을 준수하여 부작용 없는 코드를 작성할 수 있게 합니다.



### 3. 스트림과 컬렉션의 차이점

Java Stream과 Java Collection은 모두 데이터를 처리하는 데 사용되지만, 그 접근 방식과 사용 목적에 몇 가지 중요한 차이점이 있습니다.

- **데이터 저장 vs 데이터 처리**

  - **컬렉션**: 데이터의 저장소 역할을 하며, 데이터를 구조화하여 저장하고, 탐색, 삽입, 삭제 등의 연산을 지원합니다.
  - **스트림**: 데이터를 직접 저장하지 않고, 데이터의 연속적인 처리를 위한 추상화된 인터페이스를 제공합니다. 데이터 처리에 중점을 둡니다.

- **지연 평가 vs 즉시 평가**

  - **컬렉션**: 데이터는 즉시 평가됩니다. 컬렉션 연산은 수행될 때마다 결과를 즉시 반환합니다.
  - **스트림**: 대부분의 스트림 연산은 지연 평가됩니다. 최종 연산이 호출될 때까지 중간 연산은 실행되지 않습니다.

- **순차 처리 vs 병렬 처리**

  - **컬렉션**: 기본적으로 순차적으로 데이터를 처리합니다. 병렬 처리를 위해서는 추가적인 코드가 필요합니다.

  - **스트림**: 스트림은 쉽게 병렬 처리를 지원합니다. 

    ```java
    parallelStream()
    ```

     메서드를 사용하여 병렬 스트림을 생성하고 데이터 처리를 병렬로 수행할 수 있습니다.

    ```java
    List<String> items = Arrays.asList("apple", "banana", "cherry");
    items.parallelStream().forEach(item -> System.out.println(item));
    ```

- **상태 저장 vs 상태 비저장**

  - **컬렉션**: 데이터의 상태를 저장합니다. 즉, 컬렉션 객체 자체가 데이터를 보유하고 있습니다.
  - **스트림**: 데이터의 상태를 저장하지 않습니다. 스트림은 데이터의 흐름을 나타내는 것으로, 데이터가 스트림을 통해 지나가며 처리됩니다.

- **무한 시퀀스 지원**

  - **컬렉션**: 유한한 데이터 구조만을 지원합니다. 모든 데이터는 컬렉션에 명시적으로 포함되어 있어야 합니다.

  - **스트림**: 무한 스트림을 생성할 수 있습니다. 예를 들어, 무한 반복하는 스트림을 생성하거나, 특정 패턴의 무한 시퀀스를 생성할 수 있습니다.

    ```java
    Stream<Integer> infiniteStream = Stream.iterate(0, n -> n + 1);
    ```





### 4. Java 스트림을 사용하는 사용 사례

#### 장점

**1. 높은 수준의 추상화**

스트림 API는 데이터 처리에 대해 높은 수준의 추상화를 제공합니다. 이를 통해 데이터 처리의 복잡성을 줄이고, 데이터 처리 로직을 명확하게 표현할 수 있습니다.

- **고수준 추상화**: 데이터 변환, 필터링, 집계 작업을 고수준으로 추상화하여, 복잡한 로직을 단순하게 표현할 수 있습니다.
- **메서드 체이닝**: 연속적인 데이터 처리 작업을 메서드 체이닝을 통해 일관성 있게 작성할 수 있습니다.

**예시**:

```java
List<String> names = Arrays.asList("John", "Paul", "George", "Ringo");
List<String> result = names.stream()
                           .filter(name -> name.length() > 4)
                           .sorted()
                           .collect(Collectors.toList());

System.out.println(result); // [George, Ringo]
```

여기서 `filter`, `sorted`, `collect` 연산을 메서드 체이닝을 통해 일관성 있게 작성할 수 있습니다.



**2. 재사용 가능성과 유지보수성**

스트림 API는 재사용 가능한 데이터 처리 로직을 작성할 수 있도록 지원합니다. 이는 코드의 유지보수성을 향상시키며, 코드 중복을 줄일 수 있습니다.

- **재사용 가능한 연산**: 스트림 연산은 독립적이므로, 다양한 데이터 처리 로직에서 재사용할 수 있습니다.
- **유지보수성 향상**: 데이터 처리 로직을 모듈화하여, 변경 사항을 쉽게 반영할 수 있습니다.

**예시**:

```java
public List<String> filterAndMap(List<String> names) {
    return names.stream()
                .filter(name -> name.startsWith("J"))
                .map(String::toUpperCase)
                .collect(Collectors.toList());
}

List<String> names = Arrays.asList("John", "Paul", "George", "Ringo");
List<String> result = filterAndMap(names);
System.out.println(result); // [JOHN]
```





#### 예시

1. **데이터 필터링 및 변환**:

   예를 들어, 직원 목록에서 특정 부서에 속한 직원만 필터링하고, 해당 직원의 이름 목록을 생성하는 경우를 생각해봅시다.

   ```java
   List<Employee> employees = Arrays.asList(
       new Employee("Alice", "HR"),
       new Employee("Bob", "IT"),
       new Employee("Charlie", "IT"),
       new Employee("David", "HR")
   );
   
   List<String> itEmployeeNames = employees.stream()
                                           .filter(employee -> "IT".equals(employee.getDepartment()))
                                           .map(Employee::getName)
                                           .collect(Collectors.toList());
   
   System.out.println(itEmployeeNames); // [Bob, Charlie]
   ```

2. **데이터 집계 및 통계 계산**:

   판매 데이터에서 총 판매액을 계산하는 예를 들어 보겠습니다.

   ```java
   List<Sale> sales = Arrays.asList(
       new Sale(100),
       new Sale(200),
       new Sale(150)
   );
   
   int totalSales = sales.stream()
                         .mapToInt(Sale::getAmount)
                         .sum();
   
   System.out.println(totalSales); // 450
   ```

3. **데이터 정렬**:

   학생 목록을 점수에 따라 내림차순으로 정렬하는 경우입니다.

   ```java
   List<Student> students = Arrays.asList(
       new Student("Alice", 85),
       new Student("Bob", 95),
       new Student("Charlie", 90)
   );
   
   List<Student> sortedStudents = students.stream()
                                          .sorted(Comparator.comparingInt(Student::getScore).reversed())
                                          .collect(Collectors.toList());
   
   sortedStudents.forEach(s -> System.out.println(s.getName() + ": " + s.getScore()));
   // Bob: 95, Charlie: 90, Alice: 85
   ```

4. **데이터 그룹화**:

   제품 목록을 카테고리별로 그룹화하는 예입니다.

   ```java
   List<Product> products = Arrays.asList(
       new Product("Laptop", "Electronics"),
       new Product("Shoes", "Fashion"),
       new Product("Phone", "Electronics")
   );
   
   Map<String, List<Product>> productsByCategory = products.stream()
                                                          .collect(Collectors.groupingBy(Product::getCategory));
   
   System.out.println(productsByCategory);
   // {Electronics=[Laptop, Phone], Fashion=[Shoes]}
   ```

5. **병렬 데이터 처리**:

   파일의 각 줄을 병렬로 읽고 처리하는 예입니다.

   ```java
   List<String> lines = Arrays.asList(
       "apple banana cherry",
       "dog elephant fox",
       "grape hat igloo"
   );
   
   List<String> words = lines.parallelStream()
                             .flatMap(line -> Arrays.stream(line.split(" ")))
                             .collect(Collectors.toList());
   
   System.out.println(words); // [apple, banana, cherry, dog, elephant, fox, grape, hat, igloo]
   ```

6. **데이터 검색**:

   목록에서 특정 조건을 만족하는 첫 번째 요소를 찾는 예입니다.

   ```java
   List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "David");
   
   Optional<String> firstNameWithC = names.stream()
                                          .filter(name -> name.startsWith("C"))
                                          .findFirst();
   
   firstNameWithC.ifPresent(System.out::println); // Charlie
   ```

이처럼 Java 스트림은 데이터를 필터링, 변환, 정렬, 집계, 그룹화, 병렬 처리하는 다양한 작업을 간결하고 효율적으로 수행할 수 있는 강력한 도구입니다. 특히 대량의 데이터 처리나 복잡한 데이터 변환 작업이 필요한 경우에 스트림을 사용하면 코드의 가독성과 유지보수성을 크게 개선할 수 있습니다.



### 5. 스트림의 단점

#### 1. **메모리 사용 증가**

스트림의 사용은 특히 대규모 데이터 처리 시 메모리 사용량을 증가시킬 수 있습니다.

- **중간 연산의 메모리 누적**: 스트림의 중간 연산은 데이터의 각 단계 결과를 일시적으로 메모리에 저장합니다. 대규모 데이터셋을 처리할 때 이러한 중간 결과가 메모리에 누적되면서 메모리 사용량이 급격히 증가할 수 있습니다. 예를 들어, `filter`, `map` 등의 중간 연산을 여러 번 사용하면 그 결과들이 메모리에 쌓입니다.
- **지연 평가의 문제**: 스트림은 지연 평가(lazy evaluation)를 사용하여 최종 연산이 호출될 때까지 중간 연산을 수행하지 않지만, 대규모 데이터셋의 경우 최종 연산 시 모든 데이터를 한 번에 처리하게 되므로 메모리 사용량이 급증할 수 있습니다.
- **무한 스트림**: 스트림은 무한 스트림을 생성할 수 있습니다. 무한 스트림을 사용할 때 적절한 종료 조건을 설정하지 않으면 메모리 부족 현상이 발생할 수 있습니다.

#### 2. **디버깅 어려움**

스트림은 함수형 프로그래밍 스타일로 작성되기 때문에, 디버깅이 어렵습니다.

- **람다 표현식**: 스트림 연산에서 사용되는 람다 표현식은 익명 함수로 작성되어 있어, 디버깅 시 호출 스택 추적이 어렵습니다. 람다 표현식 내부의 상태를 확인하기가 까다롭습니다.
- **연산 체인**: 스트림 연산은 체인으로 연결되므로, 중간 연산에서 발생한 문제를 파악하기 위해 각 단계를 자세히 살펴봐야 합니다.

#### 3. **복잡한 상태 관리**

스트림은 불변성을 유지하는 함수형 프로그래밍 스타일을 따르므로, 상태 변화를 관리하기가 어렵습니다.

- **상태 변화 제어**: 스트림 내부에서 상태를 변경하는 작업을 수행하기 어렵습니다. 상태 변화가 필요한 작업은 스트림을 사용하지 않고 명령형 프로그래밍 스타일로 작성하는 것이 더 적합할 수 있습니다.
- **순차 처리 부족**: 스트림은 주로 데이터를 순수 함수로 처리하기 때문에, 복잡한 상태 변화나 순차적인 처리 로직을 구현하기에 적합하지 않습니다.

#### 4. **비용이 높은 초기 설정**

스트림은 작은 데이터셋에 대해 비효율적일 수 있습니다.

- **초기 설정 오버헤드**: 스트림을 생성하고 연산을 설정하는 과정에서 오버헤드가 발생합니다. 작은 데이터셋의 경우, 이러한 오버헤드가 연산 성능보다 높을 수 있습니다.
- **단순 반복문 대체**: 작은 데이터셋에 대해 단순한 반복문을 사용하는 것이 스트림보다 더 효율적일 수 있습니다.

