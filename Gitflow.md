# Gitflow

## Pull requests
Pull requests should be checked by the lead developer(Bjorn) and have to have a message saying if the branch can or cannot be deleted. If the lead developer needs a pull request checked or happens to be sick the task of checking goes to the Colead developer(Patryk). 

## Feature branches
Each new ```feature``` should reside in its own branch, which can be pushed to the central repository for backup/collaboration. But, instead of branching off of ```main```, feature branches use ```develop``` as their parent branch. When a feature is complete, it gets merged back into ```develop```. Features should never interact directly with ```main```. 

## Art Branch
There should be only one ```art``` branch that the artist are able to work in. They can use this branch to upload their model/materials/textures and make prefabs in a new empty scene. For artists, they can do a pull request to the develop branch just like the ```feature``` branches.

## Hotfix branches
Maintenance or ```“hotfix”``` branches are used to quickly patch issues. ```Hotfix``` branches are a lot like ```feature``` branches except they're based on ```main``` instead of develop. This is the only branch that should fork directly off of ```main```. As soon as the fix is complete, it should be merged into ```main``` and ```develop```.
<br><br>
Having a dedicated line of development for bug fixes lets your team address issues without interrupting the rest of the workflow or waiting for the next release cycle. You can think of maintenance branches as ad hoc release branches that work directly with ```main```. A hotfix branch can be created using the following

## The overall flow of Gitflow is:

1. A ```develop``` branch is created from ```main```.
2. Feature branches are created from ```develop```.
3. When a ```feature``` is complete it is merged into the ```develop``` branch.
4. If an issue in ```main``` is detected a ```hotfix``` branch is created from ```main```.
5. Once the ```hotfix``` is complete it is merged to both ```develop``` and ```main```.

