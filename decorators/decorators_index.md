# Decorators

A **Decorator** is a class that enrich a `Malini\Post` with other data.
All decorators are registered in the **DecoratorRegistry**.
When registered in the **DecoratorRegistry** they are given a unque name, used by the engine to retrieve them, so they can be called in a more user-friendly way.

Custom decorators can be defined and registered in the registry; [see here how](extend-malini/create-your-own-decorator).

The core decorators are:

- [WithPostData](decorators/with-post-data), registered as `post`;
- [WithCategories](decorators/with-categories), registered as `categories`;
- [WithTags](decorators/with-tags), registered as `tags`;
- [WithTaxonomies](decorators/with-taxonomies), registered as `taxonomies`;
- [WithFeaturedImage](decorators/with-featured-image), registered as `featuredimage`;
- [WithAllMetas](decorators/with-all-metas), registered as `all_metas`.