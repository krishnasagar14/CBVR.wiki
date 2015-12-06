Welcome to the CBVR wiki!

# 1. Introduction:
The problems with text-based access to videos have prompted increasing interest in the development of video based solutions. This is more often referred to as Content Based Video Retrieval (CBVR). Content Based Video Retrieval relies on the characterization of primitive features such as colour, shape and texture that can be automatically extracted from the videos themselves. Queries to CBVR system are most often expressed as visualexemplars of the type of the video or video attributed being sought. For Example user may submit a sketch, click on the texture pallet, or select a particular shape of interest. This system then identifies those stored videos with a high degree of similarity to the requested feature.

## Content Based Video Retrieval:
Content Based Video Retrieval (CBVR) is an automatic process to search relevant video
based on user input. The input could be parameters, sketches or example images. A
typical CBVR process first extracts the image features and stores them efficiently. Then
it compares with the frames extracted from the database and returns the results. Feature
extraction and similarity measure are very dependent on the features used. In each
feature, there would be more than one representation. Among these representations,
histogram is the most commonly used technique to describe features.

## Color Retrieval:
Several methods for retrieving images on the basis of colour similarity have been described in the literature, but most are variations on the same basic idea. Each image added to the collection is analysed to compute a
colour histogram, which shows the proportion of pixels of each colour within the image. The colour histogram for  each image is then stores in then stored in the database. At each time, the user can either specify the desired
proportion of each colour or submit an example image from which a colour histogram is calculated. Either way, the matching process then retrieves those, which a colour histogram is calculated. Either way, the matching process then retrieves those images whose colour histograms match those of the query most closely.

## Texture Retrieval:
The ability to match on texture similarity can often be useful in distinguishing between areas of images with similar colour (such as blue sky and sea or green leaves and grass). A variety of techniques has been used for measuring texture similarity; the best established rely on comparing values of what are known as second-order statistics calculated from query and stored images. Essentially, these calculate the relative brightness of selected pairs of pixels from each image. From these it is possible to calculate measures of image texture such as the degree of contrast, coarseness, directionality and regularity or periodically, directionality and randomness. Texture queries can be formulated in a similar manner to colour queries, by selecting examples of desires texture a palette, orby supplying an example query image. The system then retrieves images with texture measures most similar in value to the query.