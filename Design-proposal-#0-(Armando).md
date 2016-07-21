# Design proposal #1

Here's one possible proposal. This proposal is more tied to Rails than
I'd like, but just because (eg) we require every widget to include a
partial doesn't mean that whoever uses the gem has to use that partial.

* Widget name and plugin name "metric_xxx", eg, "metric_code_climate",
camelizes to "MetricCodeClimate" classname (or something similar, but
idea is all gems/widgets have same prefix, making it easier to group
them in Gemfile, they `ls` together in models dir, etc)

* Each widget gets its own model table (widgets do not necessarily inherit from a
common model; they inherit directly from `AR::Base`), one row per project.  I realize this
ties the widgets somewhat to Rails; another possibility is to define a
generic interface `PersistedAttributes` and then use a module or
something to mix in a behavior that persists via whatever ORM you want.
But most widgets will need to store persistent state (see below).  

* Each widget comes with a directory of partials named for the widget,
of which `metric/_show.html.erb` (or `.html.haml`) is mandatory and
provides a 'default' partial suitable for encapsulating in a `div`.
Complex metrics can include additional partials referenced from within
this one.  Non-user-facing apps can ignore the existence of the partial.

* An `:install_rails` generator (eg `rails generate
github_widget:install-rails`) installs the AR migration and the widget's
views into a Rails app, and possibly modifies a user-specified AR model such 
as `Project` to add `has_many :metric_githubs` (awkward naming, I know, but 
using standard has-many convention).  Alternatively, the install generator
could just ask if the user wants to include a foreign key in the metric's table,
and the user can add the relationships herself.  The idea is that a particular 
project would want to track the history of a metric over time, hence has-many.  
Non-Rails users of the widget wouldn't use this generator at all.

### Mandatory instance attributes:

**Note:** It may make more sense to talk only of mandatory instance accessors, and have the user decide which ones are simply backed by AR accessors.  For example, one can imagine a stateless version of a widget whose `score` method  refreshes its raw data and computes the metric and whose `refreshed_at` always returns `Time.now`, and a stateful version whose `score` method also caches the most recent score in a table along with a real `refreshed_at` timestamp.  So the widget would always be required to implement all the methods, but 
an install-time option could determine which ones are implemented by a backing store.

```
  t.references :project_id  # ties each widget instance to a project
  t.datetime :refreshed_at    # when underlying project info was last (attempted to be) fetched; needed for trending
  t.string  :last_error       # error message from last refresh; if `blank?`, last refresh succeeded
  t.integer :latest_score        # latest metric score (essentially a cached value)
  t.string :project_external_id  # UID of the project w/r/t whatever external service backs this widget
                                 # (eg, Tracker project ID, Github repo name)
  t.string :project_access_token # access token(s) necessary to get project info from external service; 
                                 #  may be empty for APIs requiring no token at all.
```
                                    
### Mandatory instance methods:

```
  #score                # computes (and stores) the latest metric score
  #refresh              # refresh data from external API, if error store error info in last_error field (so this task can be run in background)
  #image_url            # if nonempty, fetchable URL that can be
                        #    directly interpolated into a view with image_tag(...)
```
  
### Mandatory class methods:

```
  human_name          # human-friendly widget name, eg "CodeClimate GPA"
```

### Mandatory API endpoints/routes

```
  GET /projects/:id/:plugin_name  
      => {"name":"CodeClimate GPA", "score":"35", "image_url":"http://..."}
```
      

## Example view implementation using this design

```  
%table
  %thead
    %th Project Name
    - MetricWidget.all_classes.each do |klass|
      %th= klass.name
  %tbody
    - @projects.each do |project|
      %tr[project]
        %td= project.name
        - project.widgets.each do |widget|
          %td
            - if widget.image?
              = image_tag widget.image_url, widget.image_url_options.merge({'align' => 'center'})
            - else
              = render :partial => widget.partial_name, :object => widget
```
