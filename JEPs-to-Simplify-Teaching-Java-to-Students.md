As we prepare to celebrate 30 years of Java technology in 2025, it’s time to pass the baton to the next generation. The Java in Education initiative looks towards Java community leaders to inspire their local community of junior developers and students to learn and use Java technology.

In the April 2024 JCP Executive Committee meeting, we discussed several Java enhancement proposals that are being developed in OpenJDK that help to support the initiative of bringing Java to the next generation of developers, making it easier to teach and to learn Java.

Some of the challenges in teaching Java to students and more junior technical professionals include Java's verbose "Hello World!" program, having access to machines that can have Java installed (Chromebooks, for example), and older curricula that don’t incorporate more modern Java features.

To specifically address the onramp of learning and teaching Java to students, this article will summarize some of the Java enhancement proposals that are currently being developed in several OpenJDK projects.

We will focus on seven JEPs (Java Enhancement Proposals) in various stages of development in OpenJDK:

JEP 222— [jshell: The Java Shell (Read-Eval-Print Loop)](https://openjdk.org/jeps/222)<BR>
JEP 330— [Launch Single-File Source-Code Programs](https://openjdk.org/jeps/330)<BR>
JEP 458— [Launch Multi-File Source-Code Programs](https://openjdk.org/jeps/458)<BR>
JEP 445— [Unnamed Classes and Instance Main Methods (Preview)](https://openjdk.org/jeps/445)<BR>
JEP 463— [Implicitly Declared Classes and Instance Main Methods (Second Preview)](https://openjdk.org/jeps/463)<BR>
JEP 476— [Module Import Declarations (Preview)](https://openjdk.org/jeps/476)<BR>
JEP 477— [Implicitly Declared Classes and Instance Main Methods (Third Preview)](https://openjdk.org/jeps/477)<BR>
JEP 494— [Module Import Declarations (Second Preview)](https://openjdk.org/jeps/494)<BR>
JEP 495— [Simple Source Files and Instance Main Methods (Fourth Preview)](https://openjdk.org/jeps/495)<BR>

Below are the parts of a program for beginners to notice when they start learning Java:

![image](https://github.com/user-attachments/assets/5d47ad21-abef-472d-baec-18fcde49acae)

Java's introductory tutorials typically start with disclaimers about **_class_**, **_public_**, **_static_**, **_System_**, and other aspects of a "Hello World!" program. A student's first exposure to Java is like clicking a license agreement's Accept button. Most people say, “The license agreement is too long and complicated, so I'll just click the Accept button and hope for the best.” In the same way, Java instructors will often tell students to “Ignore those parts of the program. We'll explain them later. ”

One of Java's underlying principles is the notion that every function belongs inside of a class. Even **_main_** – a program's starting point – is a method within a class. And you don't automatically have an instance of that class, so the **_main_** method has to be **_static_**.
 
The problem with this is that beginners need time to learn about object-oriented programming. What's second nature for experienced Java developers is mystifying for novices. Beginners don't understand how classes work until they write several programs in a language like Java. We can explain the word **_static_** several times in several different ways, but students don't understand **_static_** until they feel compelled to use it.

## A simple programming environment

With the implementation of [JEP 222](https://openjdk.org/jeps/222) in 2017, Java 9 included JShell — an environment for testing Java code snippets. JShell gives the programmer instant feedback and eliminates the need to create classes and methods. Here's a brief session in the JShell console:

_$ jshell<BR>_
_|  Welcome to JShell<BR>_
_|  For an introduction type: /help intro_

_jshell> System.out.println("Hello World!")_<BR>
_Hello World!_

_jshell> 17 * 259.03_<BR>
_$2 ==> 4403.509999999999_

_jshell> "Hello, "_<BR>
_$3 ==> "Hello, "_

_jshell>  + "friend!"_<BR>
_$4 ==> "Hello, friend!"_

_jshell> /exit_<BR>
_|  Goodbye_<BR>
_$_

In this session, the "Hello World" snippet is only one line of code. For the most part, semicolons are optional. The environment even accepts simple expressions and displays their values without the need for a **_println_** call.

In October 2023, Oracle announced a new Java extension for VS Code. The extension includes features such as autocompletion, error highlighting, hover documentation, code formatting, refactoring, and more. By adding Senthilnathan's JShell Easy extension to VS Code, a session takes on a more modern look and feel.

![image](https://github.com/user-attachments/assets/fe099277-8e9e-4fd2-964b-efd3df40492f)

## A leaner version of “Hello World!”

In September 2022, a [document ](https://openjdk.org/projects/amber/design-notes/on-ramp)by Brian Goetz suggested ways to trim the boilerplate code from Java's simplest programs. As always, the prime directive was to avoid breaking the language's well-established rules. So having **_main_** live outside of a class wasn't part of the plan. Instead, the core idea was to add an _implicitly declared class_ feature to Java. From Java's early days, the unnamed package has been implicitly declared, so the new implicitly declared class idea wasn't a shock to the system.

With the release of Java 21 in September 2023, _implicitly declared classes_ and what would eventually be called _instance main methods_ entered the language as first-time preview features.

Let’s look at an example. 

![Picture2](https://github.com/user-attachments/assets/f4d09cab-38e1-4234-8ec3-98b4e0ad9220)

With the ability to launch single-file source-code programs ([JEP 330](https://openjdk.org/jeps/330)) you could issue this command:

	java --enable-preview --source 21  Hello.java

The result was the expected **_Hello World!_** output. This less verbose program made use of two Java 21 preview features, both in [JEP 445](https://openjdk.org/jeps/445).

* A file that contains a **_main_** method doesn't have to explicitly declare a class. Java automatically wraps the file's contents in an implicitly declared class.
* A program's **_main_** method can be parameterless and doesn't have to be **_public_** or **_static_**.

## The fine print

You can use these two features independently of one another. For example, the following file has an instance main method without an implicitly declared class:

	class Hello2 {
	    void main() {
	        System.out.println("Hello World!");
	    }
	}

And this file has an implicitly declared class without an instance main method:

	static String greeting = "Hello World!";

	public static void main(String[] args) {
	    System.out.println(greeting);
	    new MyInnerClass();
	}

	static class MyInnerClass {
	    MyInnerClass() {
	        System.out.println("I'm an inner class!");
	    }
	}

In the previous example, _everything_ in the file gets wrapped inside an implicitly declared class. The class has three members – **_greeting_**, **_main_**, and **_MyInnerClass_**.

It's important to remember that a file's outermost scope must have a **_main_** method in order to have an implicitly declared class. For example, the following file's code doesn't compile:

	// THIS FILE DOESN'T COMPILE

	static String greeting = "Hello World!";

	public static void doSomething(String[] args) {
	    System.out.println(greeting);
	}

And neither does this file's code:

	// THIS FILE DOESN'T COMPILE

	static String greeting = "Hello World!";

	static class MyInnerClass {

	    public static void main(String[] args) {
	        System.out.println(greeting);
	        new MyInnerClass();
	    }
	}

Brian Goetz's original proposal referred to this type of class as an _unnamed class_. There's only so much you can do with a class that doesn't have a name. Imagine a directory containing two files. The first file is named **_MyClass.java_**:

	// MyClass.java
	void main() {
	    new Other();
	}

The second file is named **_Other.java_**.

	public class Other {

	    public Other() {
	        System.out.println("I'm an Other class instance.");
	    }
	}

With the delivery of [JEP 458](https://openjdk.org/jeps/458) and [JEP 463](https://openjdk.org/jeps/463) in Java 22, you can compile and run these two files by typing one command:

	java --enable-preview --source 22  MyClass.java

This **_java_** command doesn't put any **_.class_** files on your hard drive. With the **_java_** command, the **_MyClass.java_** file's implicitly declared class doesn't have to have a name. But you can also use the tried-and-true **_javac_** command to compile these two files:

	javac --enable-preview --source 22  MyClass.java

When you do, you get two new files named **_Other.class_** and **_MyClass.class_**. The implicitly declared class takes its name from the base name of its **_.java_** source file.

Remember that implicitly declared classes and instance main methods are Java 21 preview features. You cannot use these features in production-level code. These features may be modified or even removed completely in future versions of Java.

## JEPs 476 and 477: Can we do even better?

More features aimed at new programmers are being developed for the next few Java releases. Take a look at the following **_Welcome.java_** file:

	import java.util.Scanner;

	public class Welcome {
	    public static void main(String[] args) {
	        var scanner = new Scanner(System.in);
	        System.out.print("What's your name? ");
	        var name = scanner.nextLine();_**
	        System.out.println("Hello, " + name + "!");
	    }
	}

When we run this code, this is the result:

	What's your name? Barry Burd<BR>
	Hello, Barry Burd!

The Java features in this code aren't new. The restricted keyword **_var_** was introduced as part of Java 10, and the **_Scanner_** class dates all the way back to Java 1.5. Before Java 1.5, teaching console input to new Java programmers was much more complicated.

We can edit the **_Welcome.java_** file so that it uses Java 21 preview features. When we do, we get the following file:

	import java.util.Scanner;

	void main() {
	    var scanner = new Scanner(System.in);
	    System.out.print("What's your name? ");
	    var name = scanner.nextLine();
	    System.out.println("Hello, " + name + "!");
	}

Using the preview features in Java 21, we've made the **_Welcome.java_** file's code less verbose. But with features described in JEPs [476](https://openjdk.org/jeps/476) and [477](https://openjdk.org/jeps/477), we can do even better. Here are three of the features described in the JEPs:

* Add the ability to import all the classes in a module with a single import declaration.
* Automatically import the **_java.base_** module in all implicitly declared classes.
* Add an easy-to-use class, named **_java.io.IO_**, to the **_java.base_** module.

With the first of these features, any file can begin with a line such as:

	import module java.base;

This is useful even for seasoned developers when they are writing throw-away trial code. But, when you combine the second and third features, there is an automatic import of **_java.io.IO_**.

The proposed **_java.io.IO_** class has three static methods – two for writing to the console (**_println_** and **_print_**) and a third for prompting and reading from the console (**_readln_**). New programmers don't have to instantiate **_Scanner_** and wonder what **_System.out_** means. The resulting **_Welcome.java_** file looks like this:
 
![Picture3](https://github.com/user-attachments/assets/702d6800-f536-4b5b-904d-766044756505)

The message that a newcomer will see when they start learning Java is much more motivating compared to the older **_Welcome.java_** file:

![image](https://github.com/user-attachments/assets/0fa0bed5-6fec-4868-9307-dff5166b133d)

The preview features in Java 21 and beyond make it easier for beginners to start learning Java. The newest proposal, [Simple Source Files and Instance Main Methods (Fourth Preview)](https://openjdk.org/jeps/495), makes a slight change in terminology with _implicitly declared class_ replaced by the name _simple source file_.

The nine JEPs being developed by OpenJDK contributors along with feedback from Java community members and leaders can help to inspire the next generation of Java developers. These new features will make it easier for educators to teach Java and spread the Java in Education initiative.

Whether you are a new student just learning Java or an experienced expert, these new developments will increase your joy in writing Java programs. We encourage you to share these new features and how you implement them to raise awareness within your community.