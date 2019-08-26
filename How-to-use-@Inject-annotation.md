You can either use Metalloid's default wrappers or create your own.

Metalloid's engine initializes any class which extends `Utility.class` method.
```
public class Utility {
	protected final WebDriver driver;
	
	public Utility(WebDriver driver) {
		this.driver = driver;
	}
}
```

This class is created via `Java Reflection API` so you don't have to invoke the constructor. 
Any class can extend `Utility.class`. If you create such a class, you can use `@Inject` annotation to get an instance of your class directly.

Let's create some random class. Just for an example:
```
public class MyUtilityClass extends Utility {
    
    public MyUtilityClass(WebDriver driver) {
        super(driver);
    }
    
    public boolean isHttp() {
        return driver.getTitle().startsWith("http");
    }
    
    public boolean isHttps() {
        return driver.getTitle().startsWith("https");
    }
}
```

Now, inside our PageObject (or any other class) all you have to do is call `UtilsFactory.initUtilities(driver, this);` in the constructor to inject newly created class:
```
public class MyPageObject {

    @Inject
    private MyUtilityClass myUtilityClass;

    public MyPageObject(WebDriver driver) {
        UtilsFactory.initUtilities(driver, this);
    }
}
```

and that's it!