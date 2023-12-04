<div align="center">
  <h1>Sphinx : Documentation Tool</h1>
</div>

---

[Sphinx](https://www.sphinx-doc.org/) is a documentation generator or a tool that translates a set of plain text source files into various output formats, automatically producing cross-references, indices, etc. If you use Python for your coding, then Sphinx is the best option for documentation.

---

## More Details

You can find more details about Sphinx on their [official website](https://www.sphinx-doc.org/).

---

## Why it is called Sphinx?

The Greek sphinx had a woman's face and breasts, a lion's body, and a bird's wings. The word "sphinx" is Greek (σφίγξ), and it means "strangler," perhaps stemming from the fact that lionesses usually kill their prey by strangling it.

## Why Sphinx?

Sphinx is a preferred documentation tool for software projects due to its simplicity, powerful features, and widespread adoption. With its intuitive markup language, reStructuredText, Sphinx facilitates easy content creation while supporting automatic generation of API documentation from code docstrings.

Sphinx integrates seamlessly with version control systems, offers theming for customization, and boasts a vibrant community, making it a reliable choice for creating, maintaining, and sharing comprehensive documentation across diverse projects.

## How to Install

Before installing Sphinx, you must install Python first. Then follow these steps:

1. On Windows, open Command Prompt (Win + R and type `cmd`) and run the following command.

---

2. Install Sphinx using pip:
      -	Open a terminal or command prompt.
      -	Run the following command to install Sphinx:
           <div align="center">pip install sphinx</div>

---

3. Create a New Directory for Documentation

**Navigate to the Root Directory:**
   Open your terminal or command prompt and go to the root directory of your project using the `cd` command.

   <div align="center">mkdir docs</div>
   <div align="center">cd docs</div>

--- 

4. Run the following command to initialize Sphinx:
     <div align="center">sphinx -quickstart</div> 

---

However, sphinx-quickstart script creates a Makefile and a make.bat which make life even easier for us. These can be executed by running make with the name of the builder. For example.
<div align="center">make html</div> 

When documenting Python code, it is common to put a lot of documentation in the source files, in documentation strings. Sphinx supports the inclusion of docstrings from your modules with an extension (an extension is a Python module that provides additional features for Sphinx projects) called autodoc.

In order to use autodoc, you need to activate it in conf.py by putting the string 'sphinx.ext.autodoc' into the list assigned to the [extensions](https://www.sphinx-doc.org/en/master/usage/configuration.html#confval-extensions) config value:

<div align="center">extensions = ['sphinx.ext.autodoc']</div> 

---

You can also see the example for better understanding:
https://www.sphinx-doc.org/en/master/usage/quickstart.html#enumerate

---

Here are some pros and cons for better understanding why should we use sphinx or not for our project’s documentation. These may help for taking the decision.


 ## Advantages of Sphinx
- Simple Markup Language (reStructuredText)
- Automatic API Documentation
- Cross-Referencing Capabilities                         
- Multiple Output Formats (HTML, PDF, etc.)
- Integration with Version Control Systems
- Theming and Customization Options

## Disadvantages of Sphinx
- Learning Curve for Beginners is difficult
- Configuration Complexity
- Limited WYSIWYG Editing
- Focused on Python (may not suit non-Python projects)
- Less Suitable for Simple Projects
- Customization Challenges

---



<div align="center">
  <h1>JsDoc : Documentation Tool</h1>
</div>

**Short Description:**
JSDoc is a popular documentation tool for JavaScript. It allows adding comments to any code and generates documentation from those comments. By adding specially formatted comments directly within JavaScript source code, JSDoc enables automatic generation of comprehensive documentation. This tool promotes consistency in documentation style, enhances code readability, and facilitates communication among developers. With JSDoc, we can document functions, variables, classes, and more, providing essential information such as parameters, return types, and usage examples.

## How to Work with JSDoc

### Installation:

Install JSDoc globally using npm:


<div align="center">npm install -g jsdoc</div>

---

###  Basic Uses:
	Add JSDoc comment to JavaScript code.
Run JSDoc to generate documentation
 
jsdoc yourfile.js

---

### Configure JSDoc:
	Create a configuration file (jsdoc.json) for more control.
	Customize settings like output directory, source files, etc.

## Advantages of JSDoc:
	- Automated documentation: Generates documentation automatically from comments, reducing manual effort.
	- Standardized format: Follows a standardized format for documenting JavaScript code, making it easy to read and understand.
	- Integrated with IDEs: Many integrated development environments (IDEs) support JSDoc, providing inline documentation as we code.
	- Readability: Improves code readability by providing a clear and structured way to document functions, variables, and classes.

---

## Disadvantages of JSDoc:
	- Learning Curve: Learning the syntax and tags of JSDoc may require some initial efforts.
	- Maintenance: Requires regular updates to keep documentation in sync with code changes.
	- Overhead: For smaller projects or quick scripts, the overhead of adding detailed comments might be considered unnecessary.
	- Limited Type Inference: While JSDoc provides type annotations, it doesn’t perform type checking like TypeScript. It relies on the 
          developer to provide accurate information.




