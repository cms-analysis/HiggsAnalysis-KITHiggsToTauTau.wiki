# Coding Style Summary

This page is written to summarize the coding style that the developers of the analysis framework have agreed on.
## Code structure
* Make use of up-to-date programming paradigms
* Small and reusable functions
* Avoid redundancy at all 
  * In general: when you start to use copy&paste you violate in most cases the previous two rules!
* Keep code as simple as possible, so that everybody can quickly understand it
* Actively avoid traps and sources for possible errors of others

### Philosophy
* Avoid discussions about issues that are matter of taste
* Stick to common style
* Commit everything. Everything could be useful for someone else.

### Means to an end
* The Framework has to provide an optimal environment for a multitude of studies

### Characteristics of good code
* Flexibility: tasks, aims and studies do change by time
* Confirmability: everybody needs insight in every part of the analysis
* Effectivity: short turn arround times
* Awareness: configuration and programming errors should identified by the analysis to prevent unwanted results

### Parameters
* The standard parameters have to have a reasonable value, this means: 
  * In the C++ code, everything is disabled by default
  * A default value is only given, if it is not important that the user is aware of what he is doing. Otherwise, an error is thrown and the execution stops

### Style

#### General

* Indentation with tabs (everybody can display them as he likes)

#### C++

* Split code in header and source file whereever possible to speed up the compiling process. The only exception are templated classes or functions.

* Example header file `ClassName.h`
```c++
#pragma once

// include as few headers here as possible. Move as many of them as possible to the source file

class ClassName : public BaseClass
{
public:
	ClassName();
	void FunctionName(ComplexType const& parameterName2, int parameterName1=0);

private:
	int m_classMember = 0; // always initialise variables
};
```

* Example source file `ClassName.cc`
```c++
#include "HiggsAnalysis/KITHiggsToTauTau/interface/ClassName.h" // use full paths

ClassName::ClassName() : 
	BaseClass(0)
	m_classMember(0)
{
	// some more code
}

void ClassName::FunctionName(ComplexType const& parameterName2, int parameterName1)
{
	// code
}
```

#### Python

```python
```

#### Bash


```bash
```

## Additional tools

If you for somereason don't like to code in gedit you might want to set up sublime, eclipse or atom.

### Editing Setting Eclipse editor in Aachen
* open eclipse from terminal after soursing everything with some setki* shortcut
* new project -> name, C++ proj -> Next
* Makefile project -> Next
  * empty proj
  * linux GCC
  * Choose location
* Advance settings
  * C++ General
    * Paths and Symbols -> Add -> Variables
      * $CMSSW_BASE/src
      * ROOTSYS/include
      * CMSSW_RELEASE_BASE/src
      * CMSSW_FWLITE_INCLUDE_PATH
* that's it, just wait


[Link to Twiki](https://twiki.cern.ch/twiki/bin/view/Main/ParrachoEclipseCMSSW)