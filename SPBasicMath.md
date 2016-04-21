# SPBasicMath
```objc
/**
 *  Distinguish the lengths of two arrays are equal or not.
 *  If the numbers of the two arrays are same, return Yes,
 *  Otherwise, return No.
 *
 *  @param firstArray  The first array
 *  @param secondArray The second array
 *
 *  @return Yes or No.
 */
+ (BOOL)LengthIsEqualWithFirstArray:(NSArray *)firstArray andSecondArray:(NSArray *)secondArray;

/**
 *  Get the mean of the array.
 *
 *  @param array The array need calculate.
 *
 *  @return The mean of the array.
 */
+ (double)MeanOfArray:(NSArray *)array;

/**
 *  Get the Standard Deviation S of the Array.
 *
 *  @param array The array need calculate.
 *
 *  @return The S of the array.
 */
+ (double)StandardDeviationOfArray:(NSArray *)array;

/**
 *  Euclidean Distance
 *
 *  @param fArray  The first vector
 *  @param sArray The second vector
 *
 *  @return Distance.
 */
+ (double)EuclideanDistanceWithFirstArray:(NSArray *)fArray toSecondArray:(NSArray *)sArray;

/**
 *  Also called CityBlock Distance
 *
 *  @param fArray  The first vector
 *  @param sArray The second vector
 *
 *  @return Distance.
 */
+ (double)ManhattanDistanceWithFirstArray:(NSArray *)fArray toSecondArray:(NSArray *)sArray;

/**
 *  Chebyshev Distance
 *
 *  @param fArray  The first vector
 *  @param sArray The second vector
 *
 *  @return Distance.
 */
+ (double)ChebyshevDistanceWithFirstArray:(NSArray *)fArray toSecondArray:(NSArray *)sArray;

/**
 *  Minkowski Distance
 *  Minkowski Distance is not a kind of distance,
 *  it is kinds of distance.
 *
 *  When parameter P is equal to 1, it's Manhattan Distance.
 *  When P is equal to 2, it's Euclidean Distance.
 *  When P is equal to ∞, it's Chebyshev Distance.
 *
 *  @param fArray    The first vector
 *  @param sArray    The second vector
 *  @param parameter The variable parameter
 *
 *  @return Distance.
 */
+ (double)MinkowskiDistanceWithFirstArray:(NSArray *)fArray toSecondArray:(NSArray *)sArray andParameter:(int)parameter;
