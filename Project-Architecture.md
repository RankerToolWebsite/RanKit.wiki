A web-application project used to visualize and build rankings. 

# RANKit

## Directory Structure

Reducing a large project into a smaller and reusable application allows for easier addition of new features that are more maintainable and easier to identify errors with. Flask provides a method, called Blueprints, to separate distinct sections of the high level website structure and the code’s function. 

There are three important parts of a Python project: template files, static files and view files. Template files are the raw HTML files. Static files contain images, CSS styles, javascript functions, and videos. The view files are responsible for routing information, by identifying an endpoint and choosing the appropriate template file to load. 

There are two ways to structure directories: functional and divisional. For a functional structure, each part of the project is grouped together. Templates, static files and views are separated into directories, with a subset in each per Blueprint.

rankit/
    static/
    templates/
        home/
        build/
        explore/
    views/
        home.py
        build.py
        explore.py

The divisional structure establishes greater separation between the blueprints. The parts of the project correspond to the Blueprint they belong to, such that all templates, static files and views are found under the specific Blueprint.

rankit/
    home/
        views.py
        templates/
        static/
    build/
        views.py
        templates/
        static/
    explore/
        __init__.py
        views.py
        templates/
        static/

For projects with tighter coupling in between Blueprints, the functional structure is ideal as it allows components to interact and share general layouts. For projects with looser coupling, divisional structure is beneficial. RANKIT uses divisional structure because the tool consists of two independent projects (Build, and Explore), which, while can and are encouraged to work together, do not depend on one another and can be used separately. Furthermore, the expansion of RANKIT would be simplified if new tools can be added and old ones removed independently from one another. 

