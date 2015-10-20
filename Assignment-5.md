What is mutable and immutable objects?
A mutable string can be changed, and an immutable string cannot be changed.
String str="Good";
str=str+" Morning";
and other way is, StringBuffer str= new StringBuffer("Good"); str.append(" Morning");

In both the cases I am trying to alter the value of str. Can anyone tell me, what is difference in both case and give me clear picture of mutable and immutable objects.

String str="Good";
str=str+" Morning";
In the above code you create 3 String Objects.

"Good" it goes into the String Pool.
"Morning" it goes into the String Pool as well.
"GoodMorning" created by concatenating "Good" and"Morning" . This guy goes on the Heap.

Note : Strings are always immutable. There is no, such thing as a mutable String. str is just a reference which eventually points to "GoodMorning". You are actually, not working on 1 object. you have 3 distinct String Objects.


StringBuffer str= new StringBuffer("Good"); str.append(" Morning");
StringBuffer contains an array of characters. It is not same as a String.

 The above code adds characters to the existing array. Effectively, StringBuffer is mutable, its String representation isn't.
What is difference between mutable and immutable String in java

immutable exist, mutable don't.
In Java, all strings are immutable. When you are trying to modify a String, what you are really doing is creating a new one. However, when you use a StringBuilder, you are actually modifying the contents, instead of creating a new one.
Java Strings are immutable.

In your first example, you are changing the reference to the String, thus assigning it the value of two other Strings combined: str + " Morning".

On the contrary, a StringBuilder or StringBuffer can be modified through its methods.

In your StringBuffer example you are not altering the value of str, and in your String example you are not altering the state of the String object.

The most poignant way to experience the difference would be something like this:

static void change(String in) { 
  in = in + " changed";
}

static void change(StringBuffer in) {
  in.append(" changed");
}

public static void main(String[] args) {
   StringBuffer sb = new StringBuffer("value");
   String str = "value";
   change(sb);
   change(str);
   System.out.println("StringBuffer: "+sb);
   System.out.println("String: "+str);
}



What are mutable objects and immutable objects?
An Immutable object is a kind of object whose state cannot be modified after it is created. This is as opposed to a mutable object, which can be modified after it is created.

In Java, objects are referred by references. If an object is known to be immutable, the object reference can be shared. For example, Boolean, Byte, Character, Double, Float, Integer, Long, Short, and String are immutable classes in Java, but the class StringBuffer is a mutable object in addition to the immutable String.

class Program {
  public static void main(String[] args) {
    String str = "HELLO";
    System.out.println(str);
    str.toLower();
    System.out.println(str);
  }
}
The output result is

HELLO
HELLO
From the above example, the toLower() method does not impact on the original content in str. What happens is that a new String object "hello" is constructed. The toLower() method returns the new constructed String object's reference. Let's modify the above code:

class Program {
  public static void main(String[] args) {
    String str = "HELLO";
    System.out.println(str);
    String str1 = str.toLower();
    System.out.println(str1);
  }
}
The output result is

HELLO
hello
The str1 references a new String object that contains "hello". The String object's method never affects the data the String object contains, excluding the constructor.

In Effective Java, Joshua Bloch makes this recommendation: "Classes should be immutable unless there's a very good reason to make them mutable....If a class cannot be made immutable, you should still limit its mutability as much as possible."


