# Documenting Sinatra Routes

Sinatra style DSL routes can be easily documented with YARD's new 0.7.0 DSL
support. Traditionally you would use a plugin to document these routes (and
you can still use [yard-sinatra](http://rubygems.org/gems/yard-sinatra)), but
now you can write documentation without any plugins. To do this, you would
simply define your `get` methods using the `@method` tag:

    class Application < Sinatra::Base
      # @method get_js
      # @overload get "/javascripts/*.js"
      # Gets all Javascripts
      get "/javascripts/*.js" do |uri_path|
      end

      # @method get_css
      # @overload get "/stylesheets/*.css"
      # Gets all stylesheets
      get "/stylesheets/*.css" do |uri_path|
      end

      # @method get_images
      # @overload get "/images/*"
      # Gets all images
      get "/images/*" do |uri_path|
      end
    end
    
The only important note is that `@method` declarations must include a unique
method name. They cannot all be `get` or YARD will detect these as the same
method (and override your documentation). After defining this unique method,
we can customize the signature part with an `@overload` tag.

## DRYing up With Macros

YARD 0.7.0 also introduces macros, which allows us to make this example even
more DRY. As you may have noticed, there is much duplication in the `@overload`
tag, and, in some sense, it need not even be present. YARD can mostly factor
out this tag by defining an ["attached" macro](wiki/GettingStarted) on the
first `get` call. We end up with nothing more than:

    class Application < Sinatra::Base
      # @macro [attach] sinatra.get
      #   @overload get "$1"
      # @method get_js
      # Gets all Javascripts
      get "/javascripts/*.js" do |uri_path|
      end

      # @method get_css
      # Gets all stylesheets
      get "/stylesheets/*.css" do |uri_path|
      end

      # @method get_images
      # Gets all images
      get "/images/*" do |uri_path|
      end
    end
    
The final result yields:

![Sinatra Routes Documented](images/sinatra-routes.png)

This same technique can be used to attach a macro to `post` calls as well.
