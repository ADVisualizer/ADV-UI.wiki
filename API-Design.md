#Useful Links
- [Design tips for Library APIs](https://staltz.com/api-design-tips-for-libraries.html)
- [Best Practices for Code documentation](https://dzone.com/articles/best-practices-of-code-documentation-in-java)
- [Tag Descriptions for JavaDoc Tags](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html)
-[Java Doc Style Guide](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html#styleguide)
- [Golden Rules of Code Documentation](https://blog.jooq.org/2013/02/26/the-golden-rules-of-code-documentation/)


# Versioning:
Use [Semantic Versioning](https://semver.org/)

The golden rules here are to use an [X].[Y].[Z] versioning scheme that can be summarised as follows:

- If a patch release includes bugfixes, performance improvements and API-irrelevant new features, [Z] is incremented by one.
- If a minor release includes backwards-compatible, API-relevant new features, [Y] is incremented by one and [Z] is reset to zero.
- If a major release includes backwards-incompatible, API-relevant new features, [X] is incremented by one and [Y], [Z] are reset to zero.
