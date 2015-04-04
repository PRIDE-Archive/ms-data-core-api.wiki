Example of Reading and mzML file:

```java

MzMLControllerImpl mzMLController = new MzMLControllerImpl(inputFile);

/** Retrieve the file metadata including contacts File Description, etc**/
ExperimentMetaData metada = mzMLController.getExperimentMetaData();

/** Retrieve the Sample information **/
List<Sample> samples = mzMLController.getSamples();

/** Retrieve the List of Softwares used to generate the file**/
List<Software> softwares = mzMLController.getSoftwares();

/** Retrieve Dta Processing steps **/
List<DataProcessing> dataProcessings = mzMLController.getDataProcessings();
        
  
        List<Comparable> ids = new ArrayList<Comparable>(mzMLController.getSpectrumIds());
        assertTrue("There should be four Spectras", ids.size()==4);
        assertTrue("The id of the first spectra should be", ids.contains("scan=19"));
        assertTrue("The id of the Four spectra should be", ids.contains("sample=1 period=1 cycle=22 experiment=1"));
    }

    @Test
    public void testGetSpectrumById() throws Exception {
        Spectrum spectrum = mzMLController.getSpectrumById("scan=20");
        assertTrue("The id of the spectra should be", spectrum.getId().equals("scan=20"));
        assertEquals("CvTerm Scan List Scan Windows", spectrum.getScanList().getScans().get(0).getScanWindows().get(0).getCvParams().get(0).getName(),"scan window lower limit");
    }

    @Test
    public void testGetChromatogramIds() throws Exception {
        List<Comparable> ids = new ArrayList<Comparable>(mzMLController.getChromatogramIds());
        assertTrue("There should be four Chromatograms", ids.size()==2);
        assertTrue("The id of the first spectra should be", ids.contains("tic"));
        assertTrue("The id of the Four spectra should be", ids.contains("sic"));
    }

    @Test
    public void testGetChromatogramById() throws Exception {
        Chromatogram chromatogram = mzMLController.getChromatogramById("tic");
        assertTrue("The id of the chromatogram should be", chromatogram.getId().equals("tic"));
        assertEquals("CvTerm Scan List Scan Windows", chromatogram.getBinaryDataArrays().get(0).getDataProcessing().getProcessingMethods().get(0).getCvParams().get(0).getName(),"Conversion to mzML");
        mzMLController.close();
    }
``