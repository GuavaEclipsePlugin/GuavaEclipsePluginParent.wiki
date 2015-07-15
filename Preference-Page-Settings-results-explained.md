## Use MoreObjects in toString Method (requires guava 18.0)
### selected
```java
package net.sf.guavaeclipse.test;

import com.google.common.base.MoreObjects;

public class SampleSimple {

  private int intValue;

  private String strValue;

  @Override
  public String toString() {
    return MoreObjects.toStringHelper(this)
        .add("intValue", intValue)
        .add("strValue", strValue)
        .toString();
  }

}
```
### deselected
```java
package net.sf.guavaeclipse.test;

import com.google.common.base.Objects;

public class SampleSimple {

  private int intValue;

  private String strValue;

  @Override
  public String toString() {
    return Objects.toStringHelper(this)
        .add("intValue", intValue)
        .add("strValue", strValue)
        .toString();
  }

}
```