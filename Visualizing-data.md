This is currently in the preliminary stages, but we'd like to use our face generation code to generate faces that represent scalar values of a dataset pulled from the US census bureau.

Our plan, as it stands, is to extract fun looking lat/long locations from Google Maps, then to use the batch functionality of the bureau's geocoding API to map from lat/long to the location format expected for API calls to the census datasets.

Once we have those indices, we can extract economic and social data about those locations, and make decisions regarding which values we should map to which degrees of freedom.

In addition, we'll need to determine how to scale those values to map meaningfully to the values expected from our deformer.  That is, if the median household income of a region is $34,000 a year, how do we map that to some value between -100 and 100?  We may, for instance, choose to compare that to a state/national median income, with the largest divergences (both positive and negative) being mapped to our endpoints, and other values being interpolated to cover that range.