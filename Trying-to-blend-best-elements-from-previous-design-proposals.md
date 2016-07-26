```rb
# Example of a simple project metric gem showing only the mandatory methods

class ProjectMetricGithub

  def initialize(credentials = {}, raw_data = nil)
    @credentials = credentials # should be a hash
    @raw_data = raw_data       # if provided (eg from cached), avoids scraping API
    @score = @image = nil
  end

  # Set the raw data directly - can be used if "client" app has cached it, eg in a table
  # Setting or refreshing raw data implies score and image are now invalid
  def raw_data=(new)
    @raw_data = new
    @score = @image = nil
  end

  # Set raw data by refreshing from API endpoint
  def refresh
    api_result = "Get url & credentials from @project, scrape raw data"
    self.raw_data = api_result
    return "truthy value iff success, which is not the same as data being non-empty"
  end

  # Compute the metric's score, and memoize it
  def score
    @score ||= "code to compute score"
  end

  # Compute a pretty picture, and memoize it
  def image
    @image ||= "code to compute image"
  end

end

#------------ everything below here is client-app-specific --------

# I stipulate the existence of two class methods, metric_names and class_for, viz.:
#
#    ProjectMetric.configure do
#      add_metric :project_metric_github
#      add_metric :project_metric_code_climate
#    end
#
#    ProjectMetric.metric_names   # =>  ["github", "code_climate"]
#    ProjectMetric.class_for("code_climate"  # => ProjectMetricCodeClimate
#
#  Use in a Rails app that has the following code:
#

class MetricConfig < ActiveRecord::Base
  belongs_to :project
  # columns:
  #   references :project
  #   datetime :created_at
  #   string :metric_name
  #   text :credentials   eg {:url => 'http:...', :api_token => 'TOKEN'}
  #   text :options    - hash of options that control metric's behavior, eg thresholds
  # indexed on project_id and metric_name
  serialize :credentials, Hash # credentials should be a longtext field
  serialize :options, Hash # credentials should be a longtext field
end

class MetricSample < ActiveRecord::Base
  belongs_to :project
  default_scope order('created_at DESC') # always returned in most-recent-first order
  # columns:
  #   references :project
  #   string :metric_name
  #   datetime :created_at
  #   text :raw_data
  # indexed on project_id and metric_name
end

class Project < ActiveRecord::Base
  has_many :metric_configs
  has_many :metric_samples

  attr_reader :current_scores # => {'github' => 80, 'code_climate' => 95}
  attr_reader :current_images # => {'github' => 'data://...', 'code_climate' => 'data://'}

  def update_scores_and_images
    # Compute and cache newest scores and images based on latest sample data.
    # optional logic here to short-circuit the method if no new samples since last update
    ProjectMetric.metric_names.each do |metric|
      latest_sample = self.metric_samples.where(:metric_name => metric).first
      metric_instance = class_for(metric).new({}, latest_sample.raw_data)
      @current_scores[metric] = metric_instance.score
      @current_images[metric] = metric_instance.image
    end
  end

  def refresh_all_metrics!
    # Update (re-sample) all metrics for this project
    ProjectMetric.metric_names.each do |metric|
      # get credentials hash for this metric
      credentials_hash = project.metric_configs.where(:metric_name => metric).credentials
      sample = ProjectMetric.class_for(metric).new(credentials_hash) # abstract factory
      if (sample.refresh)
        project.metric_samples.create!(:metric_name => metric,:raw_data => sample.raw_data)
      end
    end
  end

end

class ProjectsController < ApplicationController

  def show
    @project = Project.find params[:id]
    @project.update_scores_and_images
    # now the view can look at @project.current_scores and @project.current_images
  end
end

```

# To add a new metric

Add it to the `configure` block.  No other changes needed.

# To remove a metric, and purge any vestiges of it

Remove it from `configure` block, and optionally run these:

```
MetricConfig.execute("DELETE FROM metric_configs WHERE name='#{metric_name}'")
MetricSample.execute("DELETE FROM metric_samples WHERE name='#{metric_name}'")
```
