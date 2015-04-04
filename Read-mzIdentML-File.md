```java

/** Create an mzIdentML file **/ 
MzIdentMLControllerImpl mzIdentMlController = new MzIdentMLControllerImpl(inputFile, true);

/** Create the Spectra files **/
List<File> fileList = new ArrayList<File>();
fileList.add(filems);

/** Add MS files **/         
mzIdentMlController.addMSController(fileList);
        


```