# Tutorial Java

Hello World in Java programming language.

### Requirements

* `javac`, the Java compiler (`apt-get install java` or `brew cask install java`)

### Running

1. Create a file named `Tutorial.java` (must be in `CamelCase`) and put this content inside it:
```
public class Tutorial {                              
    public static void main(String[] args) {         
        System.out.println("hello world, engineer!");
    }                                                
}                                                    
```
2. Run `javac Tutorial.java` (it will compile and generate the file `Tutorial.class`)
3. Run `java Tutorial` (it will execute and print "hello world, engineer!" on the screen)