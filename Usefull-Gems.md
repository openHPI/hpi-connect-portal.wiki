# Usefull Gems

This document contains some information about gems, that we already use in (parts of) our project. This should make it easier for everybody to understand how the gems code is integrated, so it can be used throughout the project. If you include a new usefull gem, please add a section to this document. 

### CanCan ([Github Site](https://github.com/ryanb/cancan))

CanCan is an authorization library for Ruby on Rails which restricts what resources a given user is allowed to access. All permissions are defined in a single location (in our case the 'ability.rb' model) and not duplicated across controllers, views, and database queries.
There are already some rules in our ability.rb but especially for more complicated rule (e.g. depending on associated objects) you should have a look at the Github Site and its comprehensive wiki pages (e.g. [here](https://github.com/ryanb/cancan/wiki/defining-abilities) for ability defining).

### HasScope ([Github Site](https://github.com/plataformatec/has_scope))

HasScope allows you to easily create controller filters based on your resources named scopes. To use it just add 'has_scope' declarations to your controller, that will link params to scopes of the corresponding model. Then with 'apply_scopes(Graduation).all' in your action it will automatically apply all the scopes whose parameters aren't blank to your query. For further information on possible options see the Github Page or have a look at the JobOffers controller and model, where this gem is already used.
