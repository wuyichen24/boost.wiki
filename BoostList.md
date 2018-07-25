BoostList is based on ArrayList. But it provides you the different way to loop or manipulate the elements in the a list, and also convert the list to map structure.
For example, if you want to loop on each element in string list, the traditional way is
```java
for (String str : stringList) {
    System.out.println(str);
}
```
But for BoostList, you can do it like:
```java
stringBoostList.foreach(new VoidFunction<String>() {
    public void call(String str) {
       System.out.println(str);
    }
});
```
### Methods for BoostList
