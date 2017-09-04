# Demand
## Problem Description And Context

Over the last 20 years, electron microscopy has developed from a technique that provides magnified images to become a complex ultra-high resolution analytical tool. Data sets are no longer single qualitative images, but collections of quantitative multi-channel signals. Image forming conditions are changed in a controlled manner and dynamic experiments are performed within the microscope while recording a stream of data that is then analysed to extract information about the sample.

This new approach to using an electron microscope makes developing software to control the experiments and to process the resulting data an integral part of creating and improving electron microscopy techniques. Developers in this area need a suitable software platform to build their innovative solutions on, whilst research in this area yields new software, hardware and formats for data.

Currently, the software landscape for electron microscopy is split into three categories: Closed Source software that is developed by hardware vendors to control their own products; Closed Source commercial application software for data acquisition and analysis; and data analysis and visualization routines that scientific research groups develop as part of their activities and share under varying terms and conditions.

Recently, pixelated detectors have been developed for scanning transmission electron microscopy (STEM) with resolutions of 256 × 256 pixels and better, frame rates above 1000 frames per second, and exceptional dynamic range and radiation hardness. For the first time, such detectors allow efficient capture of a complete frame of the scattered beam intensity for each scanned pixel. Such novel pixelated detectors have been used to measure nanoscale electromagnetic fields, ptychography for mapping the structural properties of materials at both nm resolution and atomic resolution. However, software support for these detectors is still in its infancy, with image capture and very basic analysis capabilities provided by the detector vendors, and one-off experimental data analysis scripts developed by individual users, including our own institute. The goal of the VIDEO project is to combine these efforts and create full software support for pixelated STEM as a starting point for a fully open, interoperable and standardized software platform for electron microscopy.

## Current Solutions

The current software landscape makes it very difficult to create interoperable solutions, both for vendors and for users. Vendors are currently reluctant to open the interfaces to their products because they see this as a method to keep competitors out. Code written by scientists for individual research projects does not always meet the quality and professional support requirements necessary for production-quality systems and may be released under incompatible licenses. 

Automated workflows for electron microscopy are particularly difficult to implement under such conditions. Users are currently required to repeatedly perform routine tasks manually, simply because a vendor only provides a graphical user interface to control their product and not an application programming interface (API). For that reason, standardized interfaces and a robust shared software infrastructure on which to build innovative solutions such as, for example, active feedback to stabilize instrumental conditions must be established in electron microscopy.

Furthermore, Open Science requires that the data and metadata generated in experiments can be accessed and re-analysed in a reproducible manner. To achieve this goal, data formats need to be standardized and open, and the processing algorithms must be documented and accessible, ideally in the form of Open Source so that the processing steps between raw data and result can be reproduced and analysed in appropriate detail. The undocumented file formats and Closed Source nature of current software for electron microscopy are a major obstacle to the advancement of electron microscopy and its practical applications.

## Benefits Of New Solution

Electron microscopy is one of the fundamental analytical tools for science and technology in both industry and academia, with tens of thousands of instruments around the globe. Almost any transmission electron microscope can be upgraded with the detectors and software for pixelated STEM, thereby greatly enhancing the capabilities and useful life of older instruments. A strong platform for software development is particularly important for the success of pixelated STEM because software is essentially taking over the function of electron lenses; innovation will therefore be driven by improvements of the software.

Open Standards and a collaboratively developed software platform for instrument control, data acquisition and data analysis will make it easier for hardware vendors to integrate and support their products on existing electron microscopes. It will enable a number of additional business models such as the development of customised microscopy and automation solutions. Furthermore, it will empower end users to participate and control the development of the tools that they use, and it will create the conditions for users to share their methods and data, and to contribute improvements back to the project.

The open infrastructure that will be created with this PoC project is expected to expand its scope step by step towards general electron microscopy after it has established itself for pixelated STEM. At every step, the project will help to make software and method development more efficient by pooling resources for a shared infrastructure instead of re-inventing the wheel at each user&#39;s and manufacturer&#39;s location. It will allow innovative solutions such as active feedback for stabilization to be developed that combine automated control of different aspects of an electron microscopy and, ultimately, give users improved tools at lower cost to perform their work in research and development. 

Open Source and collaborative software development can have many advantages when compared to Closed Source models (Table 1). As a drawback, they usually cannot rely on revenues from software sales to finance their expenses. They have to encourage stakeholders to support the project with money or in-kind contributions instead while receiving the final product at no charge. Each contribution should therefore have immediate benefits for the contributing party, such as recognition, support or influence.

The greatest driver for any successful Open Source project is the demand from users who require such software for their daily work. Practical, useful software will attract new users who will then extend the software for their own purposes and re-contribute these changes to the project. Combining all the separate efforts by different groups, including ours, into an attractive minimum viable product (MVP) is therefore a core activity within the project. This &quot;lean startup&quot; approach will validate that the project achieves sufficient market traction to drive standardization efforts for APIs and file formats, and build sufficient competitive pressure for hesitant vendors to open the interfaces to their products.

Table 1: Overview of immediate benefits of collaborative Open Source projects

| Feature     | Stakeholder                   | Benefits |
| ---         | ---                           | ---      |
| Open Source | Scientific users              | ++Full control over experiments.
|             |                               | ++Unrestricted modification and publication of code and data.
|             |                               | ++Free redistribution of novel methods for maximum impact.
|             |                               | ++Partners with less funding are able to participate.
|             | Commercial users              | ++Free to optimize and extend for own use and integration.
|             | Hardware and software vendors | ++Lower entry barrier and shorter time-to-market.
|             |                               | ++Lower development and support cost for application software.
|             |                               | ++Building on existing code with a focus on improvements.
|             | Funding agencies              | ++Lower license costs for funded users.
|             |                               | ++Funded work is freely available, thereby maximizing impact.
| Collaborative development | All stakeholders | ++Developments are tailored to the needs of stakeholders.
|                           |                  | ++Diverse partners bring a broad portfolio of expertise.
|                           |                  | ++Development, support and maintenance on many shoulders.
|                           |                  | ++Pooling of resources instead of re-inventing the wheel. |


# Requirements

## Use Scenarios

In a first iteration, leading TEM institutes will use the software as a platform and framework to integrate, develop and test new methods for pixelated STEM. Users are experienced method developers in TEM and STEM.

In particular, researchers will integrate code that they developed into the platform to benefit from the work of others.

Methods for pixelated STEM that can be expected include:

- Measuring electromagnetic fields using image shifts
- Ptychography
- Phase and strain mapping based on scanning nanodiffraction and microdiffraction
- Combination with other data steams such as EELS, EDX, EBIC, EBAC, cathodoluminescence, conventional STEM detectors
- Virtual STEM detectors (HAADF, BF, …)

The software will be developed as a collaborative, distributed Open Source project with many contributors and users.

The platform and applications based on it will be adopted by end users for practical application of pixelated STEM.

Software vendors can use the platform as a starting point to develop customized solutions.

Hardware vendors can use the platform to create software solutions for their hardware.

The workflow of users includes instrument setup and calibration, sample surveying, switching between pixelated STEM and conventional STEM (faster overview scan), switching between pixelated STEM and EELS (pixelated detector obstructs EELS detector), data acquisition and recording, data reduction, data analysis, conversion to other formats, deriving data/media for publication, archival, browsing, import into third-party software for analysis/integrated models/…. TODO: Detailed workflows!

Long-term scans allow automated switching between drift monitoring and data recording. The drift is compensated automatically.

High-speed and slower detectors can be combined. As an example, the slow detector could integrate over the time where ten fast pixels are recorded.

Users need a visual feedback while looking around on the sample and performing test acquisitions. The result and quality of the data can to some degree only be judged after processing. That means the interface to control acquisition should somehow embed the same processing that is used for analysis for an immediate visual feedback.

The visual feedback should allow complex, custom processing routines, for example to separate domain walls in magnetic materials from the effects of crystal structure, thickness and other features that can give a visual impression similar to domain walls when simpler processing algorithms are used.

For simple algorithms, an image is generated by processing the frames/recorded data pixel-by-pixel independently of each other. That means every pixel of the generated image is exclusively derived from the data at that scanned pixel on the sample.

More complex algorithms derive a model of the sample by using data from several adjacent and overlapping scans, for example ptychography.

TODO: How to integrate simulation and acquisition?

Analysis algorithms are tested against simulated pixelated STEM data.

The acquisition and control systems can in major parts be developed and tested without access to a TEM in order to make development more efficient and flexible.  Needs some kind of dummy instruments / dummy detectors?

### Modules and re-use

Two operation modes:

- Recording of raw data and processing afterwards, possibly on a separate computer
- Recording only derived data with specific processing routines reduce file size

Data format, processing infrastructure (Hyperspy and such), data processing routines, visualization code, device API, device drivers should be modules that can be used independently. Applications:

- Use data format in an unrelated 3rd party application (very important for acceptance of data format)
  - Supported languages:
  - Python
  - C++?
  - C _basis for 3rd party bindings? Or use existing format (HDF5) and define conventions for meta data, organization of data, namespaces etc)_
- Connect 3rd party data recording and/or control solutions to the recording system, for example through a network protocol (to be selected or defined).
- Use standard libraries for data processing and contribute back to these libraries (let us not reinvent the wheel, benefit from the work of others) _Interface to embed several different processing libraries, similar to how Scipy works? TODO: List of potential libraries to support_
- Implement the same processing algorithms in another framework, i.e. implement the same processing steps with another programming language and different data formats. _Document the processing in an abstract, language-transparent way. Implementations might look &quot;weird&quot;, in particular when they are optimized to run on graphics cards or clusters._
- Use and embed external visualization libraries; contribute back to these visualization libraries (let&#39;s not re-invent the wheel!) _Interface to embed several different, unrelated visualization backends! TODO: list of potential libraries to support_
- Use the device API to control the hardware for a project where the rest of the framework is not an ideal platform.
- Implement the device API in a 3rd party device driver independently of the project _Vendors can support the framework without opening their device driver code, just by providing a binary driver_
- Use the framework to set up highly automated, scripted experiments
- Link simulation and experiment

### Data reduction

The data rates will be IMMENSE when fast high-resolution detectors are used. Data formats that allow _efficient_ reduction of the raw data size will be very beneficial and cost-effective. _Options to reduce the data rate include perhaps:_

- _Transparent lossless compression_ _MRCZ, gzip, lzw, …?_
- _Data format for sparse matrices, bright central spot vs. sparse outer regions?_ _Andy!_
- _Record events rather than pixels_ _&quot;list of electrons&quot;? Might be efficient when scanning large areas at high speed with low dose (bio materials), i.e. less electrons per frame than pixels per frame._
- _Low bit depth for faint signals? Perhaps even a bitmap (on/off) at low electron dose?_ _Variable bit length?_ _detect overflows!_
- _Sufficient bit depth for detectors with very good SNR that can distinguish 1,000,000 from 1,000,001 electrons_ _integers, not floats – what ranges to expect?_ _32 bit (4 billion) enough?_
- _Lossless video compression algorithms: Assume that results only vary a bit pixel-per-pixel; extract and record these differences_
- _Lossy video compression. Issue: Conventional algorithms not optimized to keep scientifically significant differences, but to keep information that is significant for the perception of the human eye!_ _(lossy)_
- _Binning (lossy)_
- _Define virtual detectors, integration over these detector channels (lossy)_
- _Exclude regions that contain no interesting data for a specific measurement (Bright field disc?_ _Crop to ROI, don&#39;t save full FOV?) (lossy)_
- _Complete processing and reconstruction of the sample resp. relevant parameters on-the-fly_ _ptychography, magnetic shift, phase/crystal structure, orientation, thickness, strain, composition? (lossy, needs to be vetted, hard to verify independently without the raw data, only for routine analysis under well-defined circumstances, should include verification step)_
- _Averaging over time for fast sensor readouts for monitoring data_
- _What about data that is not strictly part of the main image, but still relevant?_
  - _Scans of alignment marks for drift compensation during long-term measurements?_
  - _Intermittent checks of optical conditions such as ronchigrams?_

Requirements for a &quot;special&quot; format: Efficient to generate and write from detector data, efficient to transform to an input format suitable for other software packages and software libraries that are used for (S)TEM data, efficient to generate from output data of other software packages and software libraries, suitable high-quality reading and writing libraries are widely available (or at least easy to implement) under FRAND terms for the programming languages and frameworks we want to support.

### File format

What data will be combined in one file? In which situations are separate files better?

&quot;Simple things should be simple, and complex things should be possible&quot; (Alan Kay)

Types of experiment to consider:

- Simulated or measured?
- Tomogram / tilt series
- Focal series
- Time series / movies
- One-time high-resolution scan
- Multi-channel data
- Hologram with pairs (?) of object and reference data
  - Can be several separate pairs of the same ROI that are later integrated for better SNR.
- In-situ experiment: Change of stimulus with change of image (synchronized)
- Stroboscopic experiments
- Alignment resp. alignment check
- Various calibration runs (test samples, test measurements, whatnot)
- What about long-term scripted experiments? One file per script measurement or everything in one file?
  - _Pro combined: Clear, context-free dataset with all information_
  - _Pro separate files: File systems are very good at handling parallel reads and writes from parallel data streams and parallel processing._
  - _Con combined: Complex tree-like container files, difficult to handle with conventional scripts and tools_
  - _Option: Zip file with or without compression as a widespread container format for directory structures. Each script command gets their folder/namespace to save data?_ _Link file structure to script execution?_
  - _Option: Disk images as container combined with a file system, for example from virtualization solutions (Virtualbox, VMWare, Azure, …+ ext4, XFS, ZFS, NTFS, …)._
  - _Option: Jupyter-style or other Python-related serialization methods?_
  - _How does DM handle it today? Is that working out well?_
  - _Directory structure probably best. Let the native file system handle parallel reads and writes and deal with fragmentation. Data files correspond to a simple,well-defined experimental unit, such as a scan._

#### What data is relevant

- User data
  - Who, when, where
  - Unique file identifier?
- Detector data
  - Camera
  - Conventional STEM detectors
  - Energy-dispersive camera
  - EBIC, EBAC
  - Cathodoluminescence
  - EDX
  - EELS
  - Gas mixtures for in-situ
    - Which gases, maybe link to provenance tracking of material, analyses and such?
    - Flow rates?
    - Partial pressures?
    - Measured partial pressures?
    - Mass spectrometry raw data input stream and output stream
      - Details of that – method of ionization, calibration
    - Mass spectrometry interpretation
    - Or other relevant analysis methods (Optical absorption, emission, …)?
  - Stimuli for in-situ
  - Responses from in-situ
  - What else?
- Sample data
  - Identifier
  - Link to preparation and analysis history through UID?
    - Or include in data format? Probably too diverse and complicated
  - Author, provenance?
  - Comment fields
  - ROI descriptions and identifiers – one sample can have several different ROIs that need human-readable information and unique computer-readable identifiers
  - Position and orientation relative to coordinate system (absolute registration of each detector frame – link each pixel to absolute sample coordinates, each diffraction spot to area, absolute angle and direction relative to sample)
    - Needs several interdependent data streams: Stage position, sample holder position, measurements of alignment marks, transformation through microscope optics, post-treatment for fine alignment, … what else?
    - Draw from GIS tools? Greg!
  - Composition information, layer stacking
    - Ideally machine-readable and linking regions, coordinates and compositions
    - Several separate fields for the same data:
      - Input model
      - N refinement results from different methods
      - Optional link to simulated results from input model and refined models?
    - Should probably use existing format of common simulation or refinement package
    - Highly relevant for automated processing of TEM data (phase mapping, strain mapping and such): We need to feed the models with the right preconditions!
    - _Crystallographic Information Framework:_ [_http://www.iucr.org/resources/cif_](http://www.iucr.org/resources/cif) _http://it.iucr.org/Ga/contents/_
    - [_http://tcmp.ph.unimelb.edu.au/mustem/dist/muSTEM\_v4.8\_manual.pdf_](http://tcmp.ph.unimelb.edu.au/mustem/dist/muSTEM_v4.8_manual.pdf) _--&gt; &quot;xtl&quot; input format_
    - _Cerius2 Modeling Environment?_ [_http://www.chem.cmu.edu/courses/09-560/docs/msi/modenv/D\_Files.html_](http://www.chem.cmu.edu/courses/09-560/docs/msi/modenv/D_Files.html)
    - _Profex? http://profex.doebelin.org/wp-content/uploads/2015/02/Lesson-4-Crystal-structure-files.pdf_
  - Which standards exist here for lab data management?
- Microscope and detector identifiers
  - Type
  - Manufacturer
  - Serial number
  - What else?
- Detector settings
  - Frame rate
  - Resolution, binning, windowing
  - Exposure window?
  - Detector position (alignment) relative to optical system?
    - HAADF detector AND camera at different positions in the projection system!
  - Detector-specific
  - What is relevant for data evaluation?
- Detector characteristics
  - Dose-response curves (whole detector and each pixel)?
  - Noise levels?
  - Hot and dark pixels?
  - Sensitivities?
  - Spectral response?
  - What is relevant for modeling?
- Calibration data
  - What, when, where, how?
- Optical condition of the microscope
  - Illumination: Intensity and phase distribution. Which wavefront is sent through the sample?
  - Energy filtering
  - Projection: How is the passing wavefront projected on the detector(s)?
  - Apertures, phase plates, gratings, …?
  - Target optical condition
  - Actual optical condition
  - Raw data that is used to determine the actual optical condition (ronchigram, probe image, …?)
  - Magnification, focus, Cs, Cc, astigmatisms, NA, acceleration, focal length, beam current, …? What do we need to fully describe an electron-optical projection? What is a suitable data format for that?
- Other states of the instrument
  - Setpoints of optical elements (currents, voltages)
  - State of the gun
  - Vacuum levels
  - Generally all alignment and calibration data
  - Monitoring data: Temperatures, flows, currents, damping system, …
    - Perhaps different file? More relevant for other purposes.
- Validity and consistency check, &quot;sealing&quot; of data sets
  - http://www.xml.com/pub/a/2001/08/08/xmldsig.html

#### Conclusion: It needs to be a versatile, modular, extendable format!

- Needs an organization similar to W3C that curates the standard
  - _International Federation of Electron Microscopy Societies? Currently only organizing conferences; Vendors not involved yet._ __ _would need some changes there to be capable of this!_
  - [_http://cfconventions.org/Data/cf-documents/cf-governance/cf2\_whitepaper\_final.pdf_](http://cfconventions.org/Data/cf-documents/cf-governance/cf2_whitepaper_final.pdf) _as an inspiration for a governance model_
- Defined metadata and data namespaces
  - Pre-defined for some relevant data types
  - Extended iteratively with new versions of the standard
  - Manufacturer- and institute-specific regions for extensions
  - Open regions for extensions that can be incorporated into standard later
  - Can be added to well-defined parts of data sets: Many measurements involve _changing_ one of the parameters during measurements. This parameter needs to be machine-readable for each relevant portion of the data
- Define data layouts for important data types and types of measurements
  - Where does which data and metadata belong to?
  - Global vs. local metadata (individual to a specific frame,  measurement, analysis, etc)
  - &quot;Everything goes&quot; not practical for automated measurements
  - Namespace for custom data layouts – can later become part of the standard
- Different binary data encoding formats possible
  - Well-defined list of standardized encodings; all resources available under FRAND terms
    - Patent pool for encodings!
  - Chaining, i.e. encoding + compression? Maybe too complicated?
- Use container format that handles arrangement of the data on the binary level and presents it as a sort of tree structure to programmers – let&#39;s not invent a new binary container format here! Avoid having to deal with endian-ness and other architecture-dependent messes!
- In general, use pre-existing code and standards. JSON, HDF5, ZIP, and so on ; TODO list of relevant file format specific code and standards.
  - [_http://cfconventions.org/_](http://cfconventions.org/) _as an inspiration from climate science. They solved this issue for their field, essentially. Many aspects can be transferred to EM._
  - [_https://emdatasets.com/_](https://emdatasets.com/)
  - [_https://support.hdfgroup.org/HDF5/_](https://support.hdfgroup.org/HDF5/)
  - [_http://hyperspy.org/hyperspy-doc/current/user\_guide/io.html#hspy-hyperspy-s-hdf5-specification_](http://hyperspy.org/hyperspy-doc/current/user_guide/io.html#hspy-hyperspy-s-hdf5-specification)
  - _http://hyperspy.org/hyperspy-doc/current/user\_guide/metadata\_structure.html_
  - _(_ [_http://www.ccpem.ac.uk/mrc\_format/mrc\_format.php_](http://www.ccpem.ac.uk/mrc_format/mrc_format.php) _-- only as BLOB, a bit specific and unflexible IMO)_
  - [_https://github.com/pycroscopy/pycroscopy_](https://github.com/pycroscopy/pycroscopy)
- Allow embedding of popular data formats as BLOBs IF they are openly documented (ideally standardized), and high-quality reading and writing libraries can be made available under FRAND terms.
  - http://www.ccpem.ac.uk/mrc\_format/mrc\_format.php
  - How to handle metadata? Avoid double data or at least ensure that embedded metadata and external metadata related to embedded BLOBs are the same / compatible (it gets interesting with units and whatnot – consistency check should be part of test suite
  - Or merge embedded metadata into external metadata upon embedding and remove metadata from embedded BLOBs / re-embed when BLOB is exported?
- Standardize on-disk encodings and in-memory encodings / memory layout _Mapping compressed formats into memory doesn&#39;t make much sense, we need an uncompressed convenient and well-defined memory format for processing! Ideally something that numpy and other tools can use efficiently. Cache alignment, SIMD vector length and alignment, …_ _What about using the Numpy format in memory, even if the application is written in a compiled language? Use the &quot;C side&quot; of numpy, allow Python extensions that directly manipulate these data sets without copying or re-formatting._
- Browser for data and metadata
  - [https://support.hdfgroup.org/products/java/release/download.html](https://support.hdfgroup.org/products/java/release/download.html)
  - [https://emdatasets.com/viewer/](https://emdatasets.com/viewer/)
- The system should work with files that have incomplete metadata.
- Missing metadata can be added or reconstructed otherwise
- Data sets can be created from other input formats.
  - The user is supported in creating suitable metadata
- We need verification tools!
  - [https://en.wikipedia.org/wiki/Document\_type\_definition](https://en.wikipedia.org/wiki/Document_type_definition)
  - [https://en.wikipedia.org/wiki/XML\_Schema\_(W3C)](https://en.wikipedia.org/wiki/XML_Schema_(W3C))
  - [https://en.wikipedia.org/wiki/Schematron](https://en.wikipedia.org/wiki/Schematron)
  - [https://en.wikipedia.org/wiki/RELAX\_NG](https://en.wikipedia.org/wiki/RELAX_NG)
  - https://en.wikipedia.org/wiki/Document\_Structure\_Description

### User interface

The data acquisition, flow control and user interfaces can coexist in parallel on the same computer. In particular, data acquisition continues smoothly even when the user interface creates heavy system load due to, for example, processing for live visual feedback.

The system should be robust against malfunctions and continue, for example, data acquisition in the event that the display routines encounter an unexpected error, freeze or crash. _Comment: The code will be constant work in progress, programming errors and unexpected events in various subsystems can be expected on a regular basis._

The sequence, settings etc. that lead to the data should be reconstructable.

Frequent crashes and unexpected events can be expected, in particular in the beginning of development. The system creates configurable logging and tracing information to reconstruct when, where and how a malfunction occurred and what exactly happened during a measurement. The information is suitable to set up a follow-up experiment that completes an aborted experiment.

Users will leave the system running unobserved for longer acquisitions. Therefore the system can alert users of significant events (configurable) in various ways (e-mail, visual signals, audio signals, SMS, interface to other equipment monitoring systems, …).

#### Live monitor

Users need to see immediately what each detector is recording so that they can be sure the data is OK.

The raw detector data rate is way too fast for visual display and human perception. Users need either good averaged information (integrating over large, uniform sample regions at low dose) to get a good SNR in the visual feedback, or they need to get an impression of the data quality at each pixel, that means samples at intervals are taken.

The user is presented with a continuously updated real-time visual representation of the scanned region. If the processing speed of the host computer is insufficient for a live display, a version with, for example reduced resolution or simpler processing is displayed live. This view is then updated while the processing continues in the background.

Several different visual representations for the same data can be displayed in parallel, i.e. a slower, low-resolution complex processing and a fast high-resolution simple processing.

The results from several scans can be combined in one live display window, for example stitching of overlapping scans or a low-resolution overview scan with high-resolution details. Users can pan as well as zoom in and out of the overview. Users can select and group data sets in the overview, change processing and display options, view relevant meta-information. Scans can be combined at various aspect ratios, rotations, line and pixel spacings, complex patterns and even random dots, in principle – i.e. no implicit assumptions about scan pattern, direction or timing in the visual display that limit the possibilities. _Comment: Efficient display subroutines for &quot;standard&quot; scans are OK, provided more general display subroutines can be implemented, too._

Users can immediately review a data point or region while a scan continues, and then resume live monitoring.

Data to monitor is not limited to pixelated STEM data, but can include any data stream the software is recording (EELS, EDX, HAADF, …).

Additional monitors, such as specifics of the drift compensation, can be displayed.

#### Instrument control

Scan regions can be selected visually from an overview scan.

The typical sequence is

- Select scan parameters (UI or script)
- Configure system with selected parameters (detectors, scan generator, triggers etc)
- Arm system
- Wait for ready
- Initiate scan
- Collect and store data
- Wait for completion of acquisition
- Optionally, disarm, reset or deactivate system
- Wait until all data saved in correct place.

Important: Error checking, error handling.

The system should allow for fast feedback loops (TODO describe specific applications: drift compensation, feedback for optical stabilization, ….) that involve soft real-time responses to detector input data.

The system should give an estimate of the expected file size and checks for available space if that is feasible. _Comment: could be tricky for conditional statements in measurement scripts that depend on measured data without an expected default value._

TODO

#### Scripting, automation, extensions

Experiments can be automated with a suitable scripting environment.

The final goal is a scripting environment that can control all aspects of an EM experiment, directly or indirectly. That means any environment needs to be flexible and extensible enough to support this goal.

The scripting functions include instrument control and configuring detectors, configuring and initiating a scan, … TODO

The scripts should allow limited parallel operation, such as sending commands to several external systems in parallel and then waiting for responses to arrive, not doing this sequentially. Reason: Some hardware might be slow to respond.

The scripting should allow asynchronous operation in general, such as setting up event handling routines/callbacks that are executed independently of the main execution flow.

High-performance computing should probably happen in subroutines to handle the high data rates involved.

Users will frequently add or modify data acquisition, data analysis and display routines. Therefore such routines can be implemented and/or added as modules with a clean, well-documented and (later) stable API as &quot;low-level&quot; compiled routines as well as scripted macros that combine pre-existing low-level routines. The programming environment/programming model for such modules friendly towards less-experienced developers (no assembly or other &quot;weird&quot; stuff) and is robust against typical programming errors (memory management problems, pointer issues, buffer overruns and such). It should allow writing cross-platform code for the supported platforms. The modules can be added or modified without recompiling the entire software. The software runs stable even if such a module malfunctions. As long as a module is not actively used, its presence does not compromise other modules.

#### Data analysis

Processing results should be saved together with information about the input data, software versions and processing steps that lead to the result.

What about Jupyter, iphyton and such? Standardized enough to live separately from specific python versions? Backward and forward compatibility of files! Suitable for archival, open 50 years later!

### Application Programming Interface

Code can be re-used between different systems without change.  User interface and scripting use high-level commands that are abstracted from hardware. Exceptions for special hardware capabilities, but should be clearly separate from standard functions! --> &quot;general&quot; API and &quot;specific&quot; API separated. Functions may move from &quot;specific&quot; to &quot;standard&quot; as the standard evolves.  Perhaps different levels, like in SVG or CSS?

The system is safe to operate even if the application software contains programming errors. --> Safety functions are implemented in a different compartment – hardware interlocks, firmware, special drivers, etc.

- Point electronic can provide a blueprint for modular hardware abstraction layer / instrument API
- What about Nion Swift?

## Demand uncertainties

Dynamic field of research. The goal of the project is to enable applications that are yet unknown!

- Software and data format are modular, extendable, reusable, documented, suitable for parallel, distributed development processes.

## Interface With Existing Systems

Some research groups have existing code and file formats for pixelated STEM. TODO overview

[https://github.com/pycrystem/pycrystem](https://github.com/pycrystem/pycrystem)

[http://prism-em.com/](http://prism-em.com/)

[**https://docs.google.com/document/d/1cFLMqETci3MMzU8NDCySzRNZrL\_IXm5l51Rz3kqzW-Q/edit**](https://docs.google.com/document/d/1cFLMqETci3MMzU8NDCySzRNZrL_IXm5l51Rz3kqzW-Q/edit)

**File format stuff**

EMD file format - specific flavour of HDF5, designed to store experiment and simulated data.  Viewer written in c++ / qt.  Some codes to read and write EMD in python and Matlab are available, but since all EMD files are valid HDF5, any modern programming language can already read these files.  Primarily maintained by Colin, Phil, Florian.  This format is primarily for tomography, 4D-STEM and multi-dimensional STEM simulations.

EMD file format - [EMD website](https://emdatasets.com/)

_Dieter: This looks great! I guess you are aware of the Hyperspy work in this area?_ [_http://hyperspy.org/hyperspy-doc/current/user\_guide/io.html_](http://hyperspy.org/hyperspy-doc/current/user_guide/io.html#hspy-hyperspy-s-hdf5-specification)

[_http://hyperspy.org/hyperspy-doc/current/user\_guide/metadata\_structure.html_](http://hyperspy.org/hyperspy-doc/current/user_guide/metadata_structure.html#metadata-structure)

EMD file format - [EMD github repo](file:///tmp/d20170901-4-7o4zh6/%20https:/github.com/pophus/emdviewer)

HDF5: check out the [H5PY](http://www.h5py.org/) module in python

HDF5: HDF5 group [website](https://support.hdfgroup.org/HDF5/)

HDF5: The [HDFview program](https://support.hdfgroup.org/products/java/release/download.html) is very useful for looking at HDF5 and EMD datasets with a graphical user interface. In the Binary Distributions section download the HDFView+Object 2.13 installer for your platform (windows, Mac, etc.). For windows pay attention to the note in the yellow box or the program might not work correctly.

**Data preprocessing**

C code to convert .dm4 4D-STEM files into hdf5 - Yifei Meng

Matlab electron counting / clustering code - Colin Ophus

Gatan K2 extraction routine, 4D-STEM package called STEMx

(available at http://www.gatan.com/installation-instructions)

**Data processing**

_Question Dieter: What is the output data and output format of these programs? Is there more detailed information online?_

Ptychography, Wigner deconvolution reconstruction in Matlab - Hao Yang (developed at Univ. Oxford and will probably licensed and open sourced)

Matlab DPC, MIDI-STEM, STEM holography reconstruction - Colin Ophus

Digital Micrograph nanobeam electron diffraction (NBED) plug-in - Christoph Gammer

Gatan STEMx software package for NBED - Available as a 90-day free demo upon request to Gatan

Basic 4D-STEM analysis using Scikit-image - Yifei Meng

**Image and diffraction simulations**

_Question Dieter: What input formats do these programs accept for descriptions of the sample and the incident beam? What are the output formats? Do they use some common formats or are these home-grown format definitions? It should be possible to feed the output of these programs into the analysis code, right? Ideally in a closed loop: Analysis gives model of sample, model of sample gives simulated data_

Multislice simulation in Matlab - Colin Ophus

PRISM, fast STEM simulation - [Algorithm paper](https://ascimaging.springeropen.com/articles/10.1186/s40679-017-0046-1)

PRISM matlab code available upon request - Colin Ophus

GPU accelerated version by AJ Pryor in C++, [Github repo](https://github.com/apryor6/PRISM/) - repo is currently private, but will be open sourced in ~1 month.

Earl Kirkland multislice code in C: compuTEM - [SourceForge repo](https://sourceforge.net/projects/computem/)

_Dieter: The documentation of that program is rather minimalistic -- is there at least something like a man page somewhere?_

muSTEM simulation code, presently supported only for Windows and running exclisively on Nvidia GPUs - http://tcmp.ph.unimelb.edu.au/mustem/muSTEM.html

Code and file formats for X-ray crystallography might be useful for pixelated STEM. TODO list

Other useful SW?

[https://github.com/heeres/qtlab](https://github.com/heeres/qtlab)

[http://www.nion.com/swift/](http://www.nion.com/swift/)

http://pandas.pydata.org/pandas-docs/stable/

The software controls scan generators, cameras, other detectors and the microscope when it is used for acquisition. TODO list of hardware to support.

The software should allow connection to other, independent systems that, for example, handle a specific detector. _Comment: For example through a network protocol. Set detector and scan parameter, configure triggers, collect results, …_

Platforms: Windows, Mac (only data analysis), Linux (x64)  issue: How is the driver situation on vendor side?

After initial development phase: Stable APIs and file format definitions with well-managed roadmap and backwards compatibility.  Challenge: Combine rapid innovations in some parts of the project with stability in others --> Manage it like web standards?

## Operating Conditions

Run on stock workstations, PCs, laptops.

## Availability And Reliability

The software is necessary to operate the microscopy system if it is used for acquisition. Interactive use tolerates occasional problems while it is in Beta. Automated use, scripting needs a reliable system depending on the time it needs to run independently.

The system notifies operators of problems in appropriate ways. Automated use: Send notifications to e-mail or SMS for important events (configurable), logging in a text file, generate output signals for indicator lights (green, yellow, blue, red &quot;traffic light&quot; for industrial machines). Interface with general error handling infrastructure of the microscope? Option to activate detailed tracing to backtrack issues.

UNDETECTED data corruption is the biggest risk, i.e. undetected mismatch between actual instrument settings and settings saved as meta data, or corrupted data points. DETECTED data corruption can be compensated or measurements can be repeated.

## Performance

The device control and acquisition brings soft realtime requirements (fill and empty device buffers while a scan is running; coordinate device responses and error states).

Scan rates of 2000 fps (absolute minimum), target 100,000 fps (already in development, TODO at which resolution?), optimal 1,000,000 fps (Strong binning? Preprocessing on the device? Conventional detector data) should be supported by the architecture, at variable resolution or binning. TODO what do scan systems allow in terms of scan rate, resolution and such? FASTER is always an obvious direction! Physical limits around 1e9 fps or even faster?

- _API compatible with DMA, moving large amounts of data around very quickly._
  - _Configure device, transfer memory addresses_
  - _Execute command, device reads or writes memory_
  - _Block until done or callback?_
  - _Use the data, move it to another device or write to disk_
  - _Error handling_
  - _How does a userspace API for such a system look like?_
- _How to make sure such amounts of data are written to disk in time? Work like Gatan with a whole acquisition framework?_
- _Is it viable to keep the raw data in all circumstances or should we immediately preprocess?_
  - _Both options should be possible!_
- _Feed data into hardware accelerators, GPUs and such and pull back out_

_Data processing and visualization should give an immediate visual feedback._

- _Keep up with data rates!_
- _Use DMA, GPU, OpenGL, parallel processing as well._
- _Python is only glue language, the real work is done at low level in a compiled language with parallel processing_
- _GUI probably C++ and not Python? Python as an internal scripting language?_
- _All parts of the software are optimized for high throughput. Use high-performance libraries, be careful with Python!_

The software should be designed for high efficiency so that it runs on older, cheaper hardware, if possible.

It should make full use of the capabilities of multicore processors, large memory, GPUs and other accelerators, but run on a plain run-off-the-mill laptop, i.e. no hard dependency on specific hardware.

## Testing, Installation And Service

Agile, dynamic, distributed development --> needs automated test framework and continuous integration etc.

- Easy update and installation from source tree professional build and installation process from source
- Automated tests on all supported platforms before changes are integrated into main repository
- Coding conventions, docstrings and such to make the code readable
- Patch management / change management like Hyperspy or Linux kernel
- Development branches for new features
- Nightly builds with platform-specific installers
- Changelogs
- Beta releases with platform-specific installers
- Stable releases with maintenance with platform-specific installers
- Issue tracker and communication platform with all bells and whistles
- Communication of changes, give community time to respond. Predictable, responsible behaviour towards users. Don&#39;t break userspace!

## Lifetime And Disposal

Upgrade path from older to newer releases

- Import settings
- File converters
- User support
- …?

## Safety Concerns


Human and instrument safety should not be handled by the system because it is designed as a flexible development platform, not as a safety-relevant subsystem. Interlocks, emergency stop etc. handled by hardware or dedicated embedded software, NEVER by this user-space system! --> Safety-relevant SW requires a different development model, must be compartmentalized.

Remaining risks include

- Undetected data corruption
  - Mismatch between actual instrument settings and stored metadata 
	- verify after setting states; 
	- make sure drivers etc. are well-behaved; 
	- implement automated test and calibration routines
- Detected data corruption, loss of data or unusable data
  - Data loss upon loss of power (large amounts of data stored in volatile memory) 
	- keep syncing on disk, ideally in a format that supports transactions, i.e. without invalid intermediate states or easy repair of partially-written files 
	- Use transaction capabilities of modern journaling file systems?
  - Keep a record of what has been done, in particular for automated, scripted measurements
  - Separate low-level data transfer and storage from resource-intensive processing, use real time processing frameworks for low-level stuff where appropriate
- Overwriting, deleting, changing data during analysis. Issue: The volume of data might require data reduction during or after acquisition. How to make sure that accidental errors can still be undone?

## Applicable Standards

Are you aware of any applicable standards or regulations for the solution? Examples would be x-ray safety, electrical safety, machinery directive, SEMI norms, and so on.

Native file formats (HDF5, MRC, NetCDF and the like?)

- See File format for specific links

Container formats (folder structures, ZIP, file systems, VMDK, VDI, VHD, …)

Import and export formats and filters (TODO list formats to support)

Device driver APIs?

Hardware interfaces and APIs – Ethernet, USB, PCIe, …

Network protocols?

Quasi-standard processing and visualization libraries and APIs? Hyperspy, Scipy, Numpy, Boost, OpenGL, OpenCL, DirectX, SDL, … TODO collect appropriate libraries to consider
