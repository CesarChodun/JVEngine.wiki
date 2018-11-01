
# What JVEngine is 
## The goal 
<p>The main goal of JVEngine is to create simple, high performance, and multiplatform  renderer. To achieve this goal JVEngine is written in Java and is using LWJGL.  </p>

## The approach 
<p>To achieve our goal we established few rules. Here are the most basic ones that apply  across all versions:

* system independence - any non-static method should be system agnostic(does not include drivers) 

* no method/constructor should check it's compatibility with driver(this is the invocator's task)

* every public class and every public static method is a black box(user must not have to know the implementation to use the method/class) </p>