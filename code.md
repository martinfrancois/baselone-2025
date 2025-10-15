# findAny/findFirst: Find primary address

- Only use `findFirst` if order matters.
- In most cases, `findAny` will be good enough.
- Example of when to use `findFirst`:
  ```java
  Optional<String> baseUrl = Stream.of(
          System.getenv("BASE_URL"),
          System.getProperty("base.url"),
          configFile.get("baseUrl"))
      .filter(Objects::nonNull)
      .findFirst();
  ```

## Basic

```java
List<Address> primaryAddresses = customerAccount.getAddresses().stream()
    .filter(Address::isPrimary)
    .collect(Collectors.toList());
Address primaryAddress = primaryAddresses.isEmpty() ? null : primaryAddresses.get(0);
```

## Advanced

```java
Address primaryAddress = customerAccount.getAddresses().stream()
    .filter(Address::isPrimary)
    .findAny()
    .orElse(null);
```

# anyMatch/noneMatch/allMatch: Check if any items are out of stock

## Basic

### Variant 1

```java
List<Item> outOfStockItems = items.stream()
    .filter(item -> item.getStock() == 0)
    .collect(Collectors.toList());
boolean anyOutOfStock = !outOfStockItems.isEmpty();
```

### Variant 2

```java
boolean anyOutOfStock = order.getItems().stream()
    .filter(item -> item.getStock() == 0)
    .count() > 0;
```

## Advanced

```java
boolean anyOutOfStock = order.getItems().stream()
    .anyMatch(item -> item.getStock() == 0);
```

# flatMap: Check if user has required permission

## Basic

```java
for (Role role : user.getRoles()) {
    for (String perm : role.getPermissions()) {
        if (perm.equals(requiredPermission)) {
            return; // has permission
        }
    }
}
throw new AccessDeniedException();
```

## Advanced

```java
user.getRoles().stream()
    .flatMap(role -> role.getPermissions().stream())
    .filter(perm -> perm.equals(requiredPermission))
    .findAny()
    .orElseThrow(() -> new AccessDeniedException());
```

# Removing empty Optionals from a List

## Basic

### Abstract example (with Optional anti-pattern)

```java
List<String> results = new ArrayList<>();
for (Optional<String> opt : optionals) {
    if (opt.isPresent()) {
         results.add(opt.get());
    }
}
```

### Abstract example (without Optional anti-pattern)

```java
List<String> results = new ArrayList<>();
for (Optional<String> opt : optionals) {
    opt.ifPresent(result -> results.add(result));
}
```

## Advanced

```java
List<String> results = optionals.stream()
    .flatMap(Optional::stream) // since Java 9
    .collect(Collectors.toList());
```

# Collectors.joining: Product categories separated by a comma and a space

## Basic

### Without streams (before Java 8)

```java
String delimiter = ", ";
StringBuilder sb = new StringBuilder();
boolean isFirst = true;
for (Product product : products) {
    String category = product.getCategory();
    if (!isFirst) {
        sb.append(delimiter);
    } else {
        isFirst = false;
    }
    sb.append(category);
}
String result = sb.toString();
```

### With streams

```java
List<String> names = products.stream()
    .map(product -> product.getCategory())
    .collect(Collectors.toList());
String result = String.join(", ", names); // since Java 8
```

## Advanced

```java
String result = products.stream()
    .map(Product::getCategory)
    .collect(Collectors.joining(", "));
```

# min/max: Newest order

## Basic

```java
Optional<Order> newestOrder = orders.stream()
    .sorted(Comparator.comparing(Order::getCreationDate).reversed())
    .findFirst();
```

## Advanced

```java
Optional<Order> newestOrder = orders.stream()
    .max(Comparator.comparing(Order::getCreationDate));
```

# mapToInt/mapToLong/mapToDouble/mapToObj: Creating 5 order objects with the index in the name in a list

## Basic

```java
List<Order> ordersList = new ArrayList<>();
for (int i = 1; i <= 5; i++) {
    ordersList.add(new Order("Order #" + i));
}
```

## Advanced

```java
List<Order> ordersList = IntStream.rangeClosed(1, 5)
    .mapToObj(i -> new Order("Order #" + i))
    .collect(Collectors.toList());
```

# reduce: Sum of order totals

## Basic

```java
BigDecimal total = BigDecimal.ZERO;
for (Order order : orders) {
    total = total.add(order.getTotalAmount());
}
```

## Advanced

```java
BigDecimal total = orders.stream()
    .map(Order::getTotalAmount)
    .reduce(BigDecimal.ZERO, BigDecimal::add);
```

# sum: Sum of all radii of circles

## Basic

```java
double totalRadius = shapes.stream()
    .filter(s -> s instanceof Circle)
    .map(s -> (Circle) s)
    .map(Circle::getRadius)
    .reduce(0.0, Double::sum);
```

## Advanced

```java
double totalRadius = shapes.stream()
    .filter(Circle.class::isInstance)
    .map(Circle.class::cast)
    .mapToDouble(Circle::getRadius)
    .sum();
```

# parallelStream

- Only change: Replace `.stream` with `.parallelStream`
- Be careful about performance overhead!
- Parallel doesn't mean async: it's still a blocking operation!

## Example

```java
public class ParallelStreamDemo {

    public static void main(String[] args) {
        long result = LongStream.rangeClosed(1, 100_000)
                .parallel() // convert Stream to parallel
                .map(ParallelStreamDemo::heavyComputation)
                .sum();
    }

    private static long heavyComputation(long number) {
        long result = 0;
        for (int i = 0; i < 1000; i++) {
            result += (long) Math.sqrt(number * i);
        }
        return result;
    }
}
```

# sorted: Favorite products in stock, ordered by product name

## Basic

```java
List<Product> favorites = new ArrayList<>();
for (Product product : user.getFavorites()) {
    if (product.isInStock()) {
        favorites.add(product);
    }
}
Collections.sort(favorites, Comparator.comparing(Product::getName));
```

## Advanced

```java
user.getFavorites().stream()
    .filter(Product::isInStock)
    .sorted(Comparator.comparing(Product::getName))
    .collect(Collectors.toList());
```

# limit: Top 3 rated products

## Basic

```java
List<Product> sortedProducts = homepageProducts.stream()
    .sorted(Comparator.comparing(Product::getRating).reversed())
    .collect(Collectors.toList());

List<Product> topThree = sortedProducts.size() > 3
    ? sortedProducts.subList(0, 3)
    : sortedProducts;
```

## Advanced

```java
List<Product> topThree = homepageProducts.stream()
    .sorted(Comparator.comparing(Product::getRating).reversed())
    .limit(3) // no exception if less than 3
    .collect(Collectors.toList());
```

# count: Amount of unread messages

## Basic

```java
List<Message> unreadMessages = messageService.getMessages(customer)
    .stream()
    .filter(message -> !message.isRead())
    .collect(Collectors.toList());
int unread = unreadMessages.size();
```

## Advanced

```java
long unread = messageService.getMessages(customer)
    .stream()
    .filter(message -> !message.isRead())
    .count();
```

# distinct: Getting all discount codes used in orders alphabetically sorted

## Basic

```java
Set<String> discountCodesSet = new HashSet<>();
for (Order order : orders) {
    String discountCode = order.getDiscountCode();
    if(discountCode != null) {
        discountCodesSet.add(discountCode);
    }
}
List<String> discountCodesList = new ArrayList<>(discountCodesSet);
Collections.sort(discountCodesList);
```

## Advanced

```java
orders.stream()
     .map(Order::getDiscountCode)
     .filter(Objects::nonNull)
     .distinct() // order matters: better performance
     .sorted()
     .toList();  // since Java 16
```

## Pitfall

Calling `.sorted` or `Collections.sort` **without a comparator or with natural ordering** will throw `NullPointerException` if **any** element is `null`:

```java
// ❌ throws NPE
var list = List.of("c", null, "b", "a");
Collections.sort(list);
Collections.sort(list, Comparator.naturalOrder());
// ✅ safe
var list = Arrays.asList("c", null, "b", "a");
Collections.sort(list, Comparator.nullsFirst(Comparator.naturalOrder()));
Collections.sort(list, Comparator.nullsLast(Comparator.naturalOrder()));
```

# Collectors.toSet: Discount codes used in orders without duplicates

## Basic

```java
List<String> codes = orders.stream()
    .map(Order::getDiscountCode)
    .collect(Collectors.toList());
Set<String> uniqueCodes = new HashSet<>(codes);
```

## Advanced

```java
Set<String> uniqueCodes = orders.stream()
    .map(Order::getDiscountCode)
    .collect(Collectors.toSet());
```

# Collectors.toMap: Cheapest Product per Category

- Similar to `Collectors.groupingBy`, when keys are unique (every key is mapped to **exactly** one value).
- An optional third parameter can be provided, which allows to define how to handle cases where a key maps to multiple values.
- If no third parameter is provided, it will result in an exception if not unique.

## Basic

```java
Map<String, Product> cheapestByCategory = new HashMap<>();
for (Product product : products) {
    String category = product.getCategory();
    if (!cheapestByCategory.containsKey(category)) {
        cheapestByCategory.put(category, product);
    } else {
        Product currentCheapest = cheapestByCategory.get(category);
        if (product.getPrice().compareTo(currentCheapest.getPrice()) < 0) {
            cheapestByCategory.put(category, product);
        }
    }
}
```

## Advanced

```java
Map<String, Product> cheapestByCategory = products.stream()
    .collect(Collectors.toMap(
        Product::getCategory,  // must never be `null`!
        Function.identity(),   // equivalent to: p -> p
        BinaryOperator.minBy(  // optional
            Comparator.comparing(Product::getPrice)
        )
    ));
```

# Collectors.groupingBy: List of orders grouped by customer

Similar to `Collectors.toMap`, when keys are mapped to multiple values.

## Basic

```java
Map<String, List<Order>> ordersByCustomer = new HashMap<>();
for (Order order : orders) {
    String customerId = order.getCustomerId();
    ordersByCustomer
        // avoid NPE if key is absent or mapped to null
        .computeIfAbsent(customerId, c -> new ArrayList<>())
        .add(order);
}
```

## Advanced

```java
Map<String, List<Order>> ordersByCustomer = orders.stream()
    .collect(Collectors.groupingBy(Order::getCustomerId));
```

# Collectors.mapping: Group product names by category

Most useful when used together with other Collectors, like `groupingBy` and `partitioningBy`.

## Basic

```java
Map<String, List<String>> productsByCategory = new HashMap<>();
for (Product product : products) {
    productsByCategory
        .computeIfAbsent(product.getCategory(), k -> new ArrayList<>())
        .add(product.getName());
}
```

## Advanced

```java
Map<String, List<String>> productsByCategory = products.stream()
    .collect(Collectors.groupingBy(
        Product::getCategory,
        Collectors.mapping(Product::getName, Collectors.toList())
    ));
```

# Collectors.counting: Count of times an item was sold by item name

## Basic

```java
Map<String, Long> mapNameToSales = new HashMap<>();
for (Order order : orders) {
    for (Item item : order.getItems()) {
        mapNameToSales.put(item.getName(), mapNameToSales.getOrDefault(item.getName(), 0L) + 1L);
 // or: mapNameToSales.merge(item.name(), 1L, Long::sum);
    }
}
```

## Advanced

```java
Map<String, Long> mapNameToSales = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .collect(Collectors.groupingBy(Item::getName, Collectors.counting()));
```

# summingInt/averagingInt (also: `Double`/`Long`)

## Basic

```java
int totalQuantity = 0;
for (Order order : orders) {
    for (Item item : order.getItems()) {
        totalQuantity += item.getQuantity();
    }
}
```

## Advanced

```java
int totalQuantity = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .collect(Collectors.summingInt(Item::getQuantity));
```

# summarizingInt (also: `Double`/`Long`)

## Basic

```java
int sum = 0;
int count = 0;
int min = Integer.MAX_VALUE;
int max = Integer.MIN_VALUE;
for (Order order : orders) {
    for (Item item : order.getItems()) {
        int qty = item.getQuantity();
        sum += qty;
        count++;
        if (qty < min) {
            min = qty;
        }
        if (qty > max) {
            max = qty;
        }
    }
}
double average = count == 0 ? 0 : (double) sum / count;
```

## Advanced

```java
IntSummaryStatistics stats = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .collect(Collectors.summarizingInt(Item::getQuantity));

// Retrieve statistics:
// stats.getCount(), stats.getSum(), stats.getMin(), stats.getMax(), stats.getAverage()
```

# Collectors.partitioningBy: Split products up into available and out of stock

Similar result can be achieved with `groupingBy`, however:
- `partitioningBy`: **always** returns two keys: `true` and `false`
- `groupingBy`: returns a map that contains **only** the keys that **actually** occurred

## Basic

```java
List<Product> availableProducts = new ArrayList<>();
List<Product> outOfStockProducts = new ArrayList<>();

for (Product product : products) {
    if (product.getStock() > 0) {
        availableProducts.add(product);
    } else {
        outOfStockProducts.add(product);
    }
}
```

## Advanced

```java
Map<Boolean, List<Product>> partitionedProducts = products.stream()
    .collect(Collectors.partitioningBy(product -> product.getStock() > 0));

List<Product> availableProducts = partitionedProducts.get(true);
List<Product> outOfStockProducts = partitionedProducts.get(false);
```

# Collectors.teeing: Cheapest and most expensive products (since Java 12)

## Basic

```java
Product cheapest = products.get(0);
Product mostExpensive = products.get(0);
for (Product p : products) {
    if (p.getPrice().compareTo(cheapest.getPrice()) < 0) {
        cheapest = p;
    }
    if (p.getPrice().compareTo(mostExpensive.getPrice()) > 0) {
        mostExpensive = p;
    }
}
Pair<Product, Product> priceRange = new Pair<>(cheapest, mostExpensive);
```

## Advanced

```java
Pair<Product, Product> priceRange = products.stream()
    .collect(Collectors.teeing(
         Collectors.minBy(Comparator.comparing(Product::getPrice)),
         Collectors.maxBy(Comparator.comparing(Product::getPrice)),
         (minOpt, maxOpt) -> new Pair<>(minOpt.orElse(null), maxOpt.orElse(null))
    ));
```

# takeWhile/dropWhile: Network packets before and from the first loss spike (since Java 9)

Examples assume list of packets is in chronological order.

The "spike" is the first packet where `loss > threshold`.

## Basic

```java
List<Packet> beforeFirstSpike = new ArrayList<>();
List<Packet> fromFirstSpike = new ArrayList<>();
boolean beforeSpike = true;
for (Packet p : packets) {
    if (beforeSpike && p.getLoss() <= threshold) {
        beforeFirstSpike.add(p);
    } else {
        beforeSpike = false;
        fromFirstSpike.add(p);
    }
}
```

## Advanced

```java
List<Packet> beforeFirstSpike = packets.stream()
    .takeWhile(p -> p.getLoss() <= threshold)
    .collect(Collectors.toList());

List<Packet> fromFirstSpike = packets.stream()
    .dropWhile(p -> p.getLoss() <= threshold)
    .collect(Collectors.toList());
```