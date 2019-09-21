# Accessors

An **Accessor** is a utility that defines a method to retrieve specific data related to a post.
All accessors are registered in the **AccessorRegistry**.
When defining an attribute in a `Malini\Post`, through the `addAttribute` or `addAttributes` methods, you must also specify which accessor must be used.
When registered in the **AccessorRegistry** they are given a unque name, used by the engine to retrieve them, so they can be called in a more user-friendly way.

Custom accessors can be defined and registered in the registry; [see here how](extend-malini/create-your-own-accessor).

The base accessors are:

- [BaseAccessor](accessors/base-accessor), registered as `base`;
- [ThisAccessor](accessors/this-accessor), registered as `this`;
- [AllMetaAccessor](accessors/all-meta-accessor), registered as `all_meta`;
- [MetaAccessor](accessors/meta-accessor), registered as `meta`;
- [GroupedMetaAccessor](accessors/grouped-meta-accessor), registered as `grouped_meta`;
- [MediaAccessor](accessors/media-accessor), registered as `media`;
- [PostsAccessor](accessors/posts-accessor), registered as `posts`;
- [PostAccessor](accessors/post-accessor), registered as `post`.