Rails (or Sinatra or other) app would have Project and Metric models with reciprocal has_many relations

Each metric would have a type, so all the different metrics could be stored in a single table.

Each metric would have scalar and image fields and that would allow us to host/cache svg in the app.

A ProjectMetric gem and multiple metric gems define the process to calculate scores (scalars) and generate images (metric generators).  The ProjectMetric gem takes a list of projects and adorns them with the set of metrics.  The gem can receive any array of objects that respond to the necessary project interface (get github_url, tracker_id, slack_id etc.), and generates metrics using the model specified (assuming it responds to the necessary metric interface - set type, scalar and image).  The project metric gem comes with an example PORO's for Project and Metric allowing these to be experimented with in the absence of any Rails/Sinatra model code.

To use with Rails, simply pass in an array of AR Projects and specify that they should be adorned with instances of the AR Metric class.

This approach keeps metric gems free from persistence and view dependencies (with exception of SVG)

Note that we also avoid need for separate AR models for different metrics and deploying new metric would require no changes to database ... Not that that is such a big deal - app would still need to restart to incorporate new gem (I think), but I believe writing gems would be simpler ...

----

Project model in the project metric gem would need module scoping so the namespace didn't interfere with a rails Project < AR model, as long as the two classes had a matching interface in terms of readers for project id data and marching mechanism for setting metrics:

```rb
project.github_url
project.tracker_id

project.metric << code_climate_metric
project.metric << github_metric
project.metric << tracker_metric
```

So using the gem like so 

```rb
ProjectMetric.report [ p1. p2 ]
=> [ p1, p2 ] # now with metrics added
```

In rails we would do the same but just call save on the updated projects to get metrics persisted to DB. And actually that would be what goes in the rake task, or when any project is updated (Flag to indicate 'refresh' of remote data)

We would need a translation between project metric metric and rails AR metric

We would tell the project gem the class to use to instantiate metrics.  Passing in generic metric model to have values set on them:

```rb
def assemble_project_metrics
  projects.each do |p|
    metrics.each do |m|
      mm = metric_klass.new
      get_klass(m).new(p).populate(mm) # set scalar, image and type
      p.metrics << mm
    end
  end
end
```

This separates things into metric_generators that retrieve data and the metric models which simply store them

Metric Generators would then define "calculate_scalar" and "generate_image" methods

the way the code gets used by the rails app is like so (rake task):


```rb
class Project < AR::Base
   has_many :metric
   # github_url, tracker_id
end

class Metric < AR::Base
  # timestamp, score, image, raw_data, type
end

p = Project.new

p.metrics 
=> [<Metric:type:github_project_metric, timestamp:today>, <Metric:type:github_project_metric, yesterday>, 
<Metric:type:tracker_project_metric, timestamp:today>, <Metric:type:tracker_project_metric, yesterday>,
<Metric:type:cc_project_metric, timestamp:today>, <Metric:type:cc_project_metric, yesterday>]

p.metric.where(timestamp: today)
p.metric.where(timestamp: today, type: github)
p.metric.where(timestamp: today, type: tracker)
p.metric.where(timestamp: today, type: cc)

ProjectMetric.configure do
  add_metric :github_project_metric
  add_metric :code_climate_project_metric
  add_metric :tracker_project_metric
end

projects = ProjectMetric.sample(Project.all, Metric)

projects.each { |p| p.save }

```

----

new metric

MetricCalculator
 - instance methods
  * calculate_score
  * generate_image

```rb
class MetricGithubCalculator
  def self.calculate_score

  end

  def self.generate_image
 
  end

  # def self.refresh
     # would re-grab from API, so that the generate_image is not an expensive call 
     # I'm skeptical of this optimization ...
  # end
end
```

----

Also thinking about how we can quickly generate nicer interface:

http://stackoverflow.com/questions/18063651/rails-generate-bootstrap-layout-with-bootstrap-sass-instead-of-twitter-bootstrap

https://www.sitepoint.com/twitter-bootstrap-less-and-sass-understanding-your-options-for-rails-3-1/


---

Michael talks about a pure mixin approach

```rb
module ProjectMetricGithub
  
  # assumes that class we include this in has 
  # instance setters for score and image
  # and a project that we can read gtihub_url
  
  def generate_score
    client = Octokit::Client.new(ENV(GITHUB_KEY))
    # could rely on raw_data instance variable
    score = client.get_number_prs(project.github_url)
  end

  def generate_image
    image = # however we work out our image
  end

  def get_raw_data
    @raw_data = get_data
    # grabs all necessary data
  end

  # def refresh
     # would re-grab from API, so that the generate_image is not an expensive call 
     # I'm skeptical of this optimization ...
  # end
end

metric = ProjectMetricGithub.new(project:my_proj)

metric.get_raw_data
...
metric.save
```

then in rails app

```rb

gem 'project_metric_github'
gem 'project_metric_code_climate'


class GithubMetric > AR::Base
  include ProjectMetricGithubMixin
end

class CodeClimateMetric > AR::Base
  include ProjectMetricCodeClimateMixin
end
```
