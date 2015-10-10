**Use of some string built in functions :**

`class StringsExamples{

public static String removeCharAt(String s,int pos){

return s.substring(0, pos)+s.substring(pos + 1);

}

public static void main(String arg[]){

String str1="hello ayesha";

String str2="ayesha";

StringsExamples obj= new StringsExamples();

// Comparing two strings

System.out.println("String compare output");

System.out.println(str1.compareTo(str2));

// use of lastIndexOf function

System.out.println("LAST INDEX OF FUNCTION output");

int n=str1.lastIndexOf(str2);

if(n == -1){

System.out.println(str2+"Not fount");

}

else{

System.out.println("Last occurance of "+str2+" is at index"+n);

}

// remove specific character At specific location

System.out.println("REPLACING SPECIFIC CHARACTER AT SPECIFIC LOCATION");

System.out.println(removeCharAt(str1,1));

// function for peplacing specific characters at specific locations

      System.out.println( str1.replace( 'a','e' ) );

      System.out.println( str1.replaceFirst("ay", "bb") );

      System.out.println( str1.replaceAll("h", "t") );

// convert string to upper case

String strUpper = str1.toUpperCase();

System.out.println("After and before converting string to uppercase: ");

      System.out.println("Original String: " + str1);

      System.out.println("String changed to upper case: "

      + strUpper);

}

}`

**What is mutable and immutable ??**

An Immutable object is an  object whose state cannot be changed after it is created. This is as opposed to a mutable object, which can be changed after it is created.

In Java, objects are referred by references. If an object is known to be immutable, the object reference can be shared. For example, Boolean, Byte, Character, Double, Float, Integer, Long, Short, and String are immutable classes in Java, but the class StringBuffer is a mutable object in addition to the immutable String.

