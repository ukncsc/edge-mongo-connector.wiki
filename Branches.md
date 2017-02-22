This forked repository contains two branches containing commits by NCSC:

# [master](https://github.com/ncscuk/edge-mongo-connector/tree/master)

This branch contains modifications on top of the original repository that, in theory, could be merged back upstream i.e. there is nothing specific to Edge or the NCSC within them.
* Regex exclusions of specific fields.
* Stability in the case of errors.

# [edge_extra_location](https://github.com/ncscuk/edge-mongo-connector/tree/edge_extra_location)

The purpose of the branch is to contain required modifications that are specific to the NCSCs Edge use case, and would not make sense nor be fit to be merged upstream.

### e.g.
For **longitude & latitude** values, Elasticsearch expects these points to be of 3 types:

* String: ````"41.12,-71.34"````
* Array: ````[-71.34, 41.12]````
* Object: ````{"lat": 41.12, "lon": -71.34}````

The structure of our documents containing the geolocation information in the **edge_extra** collection are not of this form, which is why we have a branch to handle this mapping. This implementation of mongo-connector becomes KB specific and is why we have not merged into [master](https://github.com/ncscuk/edge-mongo-connector/tree/master).