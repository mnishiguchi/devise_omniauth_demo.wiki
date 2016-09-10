## ActiveModel::Model

`app/models/search_form.rb`

```rb
class SearchForm
  include ActiveModel::Model

  attr_accessor :q
end
```

## ActiveRecord

`app/models/property.rb`

```rb
class Property < ApplicationRecord
  belongs_to :client
  has_many :likes, as: :likeable

  include Likeable

  scope :sorted, ->{ order(name: :asc) }
  scope :named, ->(q) { where("name ilike ?", "%#{q}%") }
end
```

## Template

`app/views/layouts/_search_box.html.slim`

```slim
    .filter_wrapper[style="margin-bottom: 20px;"]
      = form_for SearchForm.new, url: search_properties_path, html: {method: :get}, class: "form-horizontal" do |f|
        .form-group
          .input-group
            = f.search_field :q, class: "form-control"
            span.input-group-btn
              = f.button fa_icon("search", text: "Search"), class: "btn btn-default btn-search"
```

## Controller

`app/controllers/properties_controller.rb`

```rb
class PropertiesController < ApplicationController
  ...

  # GET /properties/search
  def search
    # http://api.rubyonrails.org/classes/ActiveModel/ForbiddenAttributesError.html
    @search_form = SearchForm.new(params[:search_form].permit!)
    @properties = if @search_form.q.present?
                  then Property.all.named(@search_form.q)
                  else Property.all
                  end.sorted
  end
  ...
end
```

## Resources

- [ActiveModel::Modelで簡単に検索機能追加](http://qiita.com/mnishiguchi/items/4681bb16f440d6032eaf)

