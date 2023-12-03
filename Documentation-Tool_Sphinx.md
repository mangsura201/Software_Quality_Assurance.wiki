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



