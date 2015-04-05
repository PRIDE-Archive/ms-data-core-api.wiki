```java

MzIdentMLControllerImpl mzIdentMLController = new MzIdentMLControllerImpl(inputFile);
AbstractMzTabConverter mzTabconverter = new MzIdentMLMzTabConverter(mzIdentMLController);
MZTabFile mzTabFile = mzTabconverter.getMZTabFile();
MZTabFileConverter checker = new MZTabFileConverter();
checker.check(mzTabFile);

```