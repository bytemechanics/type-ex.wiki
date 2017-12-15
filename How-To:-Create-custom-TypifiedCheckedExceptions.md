In order to be able to create custom typified exceptions you only must inherit from **org.bytemechanics.typeex.impl.TypifiedCheckedException** and override the returning **TypifiedCheckedException** methods modifying it's return type with your class name:
* _public TypifiedCheckedExceptions get();_
* _public TypifiedCheckedExceptions from(final Throwable cause);_
* _public TypifiedCheckedExceptions with(final Object... args);_

It's important to override this methods in order to be able to build you custom exceptions maintaining the fluent syntax keeping your custom type (see [#4](https://github.com/bytemechanics/type-ex/issues/4) and [#2](https://github.com/bytemechanics/type-ex/issues/2) issues).

Also you should cast the result of the superclass to your new custom exception

Example:
```Java
import org.bytemechanics.typeex.impl.TypifiedCheckedException;

public class MyCheckedException extends TypifiedCheckedException {
	
	public MyCheckedException(final ExceptionType _exceptionType,final Object... _arguments) {
		super(_exceptionType, _arguments);
	}
	public MyCheckedException(final Throwable _cause,final ExceptionType _exceptionType,final Object... _arguments) {
		super(_cause, _exceptionType, _arguments);
	}

	@Override
	public MyCheckedException get() {
		return (MyCheckedException)super.get();
	}

	@Override
	public MyCheckedException from(final Throwable _cause) {
		return (MyCheckedException)super.from(_cause); 
	}

	@Override
	public MyCheckedException with(final Object... _args) {
		return (MyCheckedException)super.with(_args); 
	}
}
```