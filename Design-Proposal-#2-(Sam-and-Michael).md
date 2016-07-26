Michael talks about a pure mixin approach, here's my interpretation of it:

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