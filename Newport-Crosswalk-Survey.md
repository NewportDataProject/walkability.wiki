# Crosswalk Project Documentation
* [Goal](#goal-everything-should-help-this-in-some-way)  
* [Core Questions](#core-questions-the-list-will-likely-evolve-as-the-problem-is-studied)  
* [Project Structure](#project-structure)

## Goal (everything should help this in some way)
The goal of the project is to review Newport’s crosswalks to make the city safer, more convenient, and more enjoyable for pedestrians.


## Core Questions (the list will likely evolve as the problem is studied)
* How well do (each of the) the existing crosswalks help?
* Will more crosswalks help? Where?
* Are there locations where additional signage will help? What signs?

### Definition of Crosswalk
From Newport City Ordinances [10.08.010](https://library.municode.com/ri/newport/codes/code_of_ordinances?nodeId=COOR_TIT10VETR_CH10.08GEPR_10.08.010DE)
> "CROSSWALK" MEANS:  
> A.  
> THAT PART OF A ROADWAY AT AN INTERSECTION INCLUDED WITHIN THE CONNECTIONS OF THE LATERAL LINES OF THE SIDEWALKS ON OPPOSITE SIDES OF THE HIGHWAY MEASURED FROM THE CURBS, OR IN THE ABSENCE OF CURBS, FROM THE EDGES OF THE TRAVERSABLE ROADWAY;  
> B.  
> ANY PORTION OF A ROADWAY AT AN INTERSECTION OR ELSEWHERE DISTINCTLY INDICATED FOR PEDESTRIAN CROSSING BY LINES OR OTHER MARKINGS ON THE SURFACE.  

## Project Structure
### Repository
The GitHub repository is the central resource for the project – it’s the place to check for definitive project information. General discussion takes place in the #roads-and-walkability channel on the Newport Data Project slack team.  
Code, documentation files, and other project files should be committed to the repository.
Datasets should be published to the [data portal](http://portal.newportdataproject.org) and included in the walkability repo as git submodules in the `/datasets` directory.

### Issues
Use issues in the GitHub repository to identify things that need to be done – new datasets, analysis tasks, code or data issues, etc. When creating an issue, provide as much information as possible, add it to the Crosswalks project, and select an appropriate category.

### Project board
The project is tracked on the Crosswalks project board in the walkability repository.

### GitHub Pages
The `gh-pages` branch is reserved for the static walkability website hosted at www.newportdataproject.org/walkability. The crosswalk-specific page should be in the `/crosswalks` folder on the `gh-pages` branch.
