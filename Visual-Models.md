Data used by the visualisations is sent to the client in JSON format, and is stored in global variables which are declared in script.js.

    var fileData = [];        // array for file data returned from server
    var sketchData = [];      // array for sketch data returned from server
    var lowerThreshold;       // minimum confidence score from user data
    var upperThreshold;       // maximum confidence score from user data

    var groupingNumber=70;    // number of 'buckets' used to compartmentalise
                              // data. Depending on the sketch, this number
                              // translates to the total number of rows or
                              // columns displayed on the canvas

    // arrays to contain file comparison data
    var leftUniqueCount = [];       
    var rightUniqueCount = [];
    var leftSharedMatchCount = [];
    var rightSharedMatchCount = [];
    var confScoreDelta = [];

Each of the three visual models uses a unique set of data. The histogram renders data from the `sketchData` array; the rotated histogram renders data from `leftUniqueCount`, `rightUniqueCount`, `leftSharedMatchCount`, and `rightSharedMatchCount`; the scatterplot renders data from the `confScoreDelta` array.

All three visual models rely on the `lowerThreshold` and `upperThreshold` values - these define the confidence score range, which is dynamically set on the server-side based on the minimum and maximum values of the uploaded file(s).

Of particular value to the histogram and rotated histogram with central axis is the “grouping number,” which specifies the number of columns (histogram) or rows (rotated histogram) displayed on the canvas. This value defaults to 70, but can be adjusted by the user with the help of a slider widget provided in the interface. The grouping number is also used on the server-side by the `parseData` method contained in the `DataParser` class; it is used with the `lowerThreshold` and `upperThreshold` values to determine the confidence score range per grouping.

    /**
     * Organises data from selected files into a multi-dimensional array *
     * (array of ArrayLists). Each ArrayList, or 'grouping' will contain *
     * confidence score values pertaining to that grouping's range.      */
     public void parseData(ArrayList fileNames, HashMap uploadedFiles) {
         // Get range for confidence score thresholds
         float thresholdRange = (upperThreshold - lowerThreshold);
         // Specify confidence score range for each grouping
         float confidenceScoreRangePerGrouping = thresholdRange/groupingNumber;

# Prototype 1: Histogram

The histogram represents the quantity of matches and distribution of confidence scores. The image below shows an example depicting two files. (Red and blue represent each file; purple signifies an overlap.)

![Prototype 1: Histogram](http://cloud.github.com/downloads/tgiunipero/silk-visualisations/sketch1.png)

The data for the histogram is rendered by looping through elements within the `sketchData` array. Each element of the `sketchData` array is an array that represents an uploaded file. The size of each file array is equal to the above-mentioned grouping number, and contains “grouping” arrays which serve as buckets to contain matches whose confidence scores fall within the given range. The structure of the 3-dimensional `sketchData` array is shown below with sample data. The histogram loops through each grouping array and displays a rectangle whose height is determined by the size of the grouping array. The width of each column is determined by the `getColumnWidth` method (contained in shared.pde), which is also necessarily affected by the grouping number.

    [                                                 // sketchData array
      [                                               // first file
        [                                             // bucket 1
          Object { e1=17, e2=15, c=0.503 },
          Object { e1=27, e2=24, c=0.5 }
        ],
        [                                             // bucket 2
          Object { e1=24, e2=21, c=0.513 },
          Object { e1=123, e2=29, c=0.511 },
          Object { e1=195, e2=15, c=0.509 },
          Object { e1=15, e2=58, c=0.510 }
        ],
        [                                             // bucket 3
          Object { e1=1, e2=1, c=0.518 },
          Object { e1=46, e2=37, c=0.518 },
          Object { e1=88, e2=57, c=0.519 }
        ],
        [ ... ]                                       // more buckets
      ],
      [ ... ]                                         // second file
    ]


The following code segment is contained within prototype1.pde’s draw method and is responsible for rendering the histogram data.

    /* Render the data */
       noStroke();
       for (int i=0; i<currentlySelected.length; i++) {
           int c = currentlySelected[i].selectionColour;       // get colour
           fill(colours.get(c));                               // set bar colour
           for (int j=0; j<sketchData[i].length; j++) {
               ArrayList currentColumn = sketchData[i][j];
               columnSize = currentColumn.length;
               if (columnSize != 0) {
                   rect(LEFT_BOUND+1 + (j*columnWidth),        // x-coordinate         
                   BOTTOM_BOUND - (columnSize * unitHeight),   // y-coordinate
                   columnWidth-1,                              // width
                   (columnSize * unitHeight) -2);              // height
               }
           }
       }

# Prototype 2: Rotated Histogram with Central Axis

The rotated histogram with central axis displays a view of shared versus independent matches. The image below portrays an example of the implementation showing a comparison of the shared and independent matches of two files. Red and blue bars represent independent matches for the first and second file, respectively; purple bars indicate matches that occur in both files.

![Prototype 2: Rotated Histogram with Central Axis](http://cloud.github.com/downloads/tgiunipero/silk-visualisations/sketch2.png)

This visualisation operates by iterating through four arrays of “file comparison” data (`leftUniqueCount`, `rightUniqueCount`, `leftSharedMatchCount`, and `rightSharedMatchCount`) to represent the size of each element as a rectangle on the canvas. The size of each array is equal to the grouping number, and each element of the array is an integer that corresponds to the number of matches occurring within the given confidence score range. The listing below shows how the draw method in prototype2.pde creates the purple bars along the central axis. Once the shared matches are rendered, the function iterates through independent matches (`leftUniqueCount`, `rightUniqueCount`) in a similar way to display rectangles that are displaced by the positions of the purple bars.

    /* Display shared matches */
       noStroke();
       fill(colours.get(2));    // set bar colour to purple
       // left file
       for (int i=0; i<rowNumber; i++) {
           if (leftSharedMatchCount[i] != 0) {
               rowWidth = leftSharedMatchCount[i] * unitWidth;
               // x-coordinate
               rect(median - rowWidth,
               // y-coordinate
               BOTTOM_BOUND - rowHeight - rowRanges[i] - 1,
               rowWidth,        // width
               rowHeight-1);    // height
           }
       }
       // right file
       for (int i=0; i<rowNumber; i++) {
           if (rightSharedMatchCount[i] != 0) {
               rowWidth = rightSharedMatchCount[i] * unitWidth;
               // x-coordinate
               rect(median,
               // y-coordinate
               BOTTOM_BOUND - rowHeight - rowRanges[i] - 1,
               rowWidth,        // width
               rowHeight-1);    // height
           }
       }

# Prototype 3: Scatterplot

The scatterplot displays differences in confidence scores for matches that occur in two files. (These are synonymous with the “shared matches” from the rotated histogram.) An image of the implementation is displayed below.

![Prototype 3: Scatterplot](http://cloud.github.com/downloads/tgiunipero/silk-visualisations/sketch3.png)

The scatterplot renders a portion of the “file comparison” data which is contained in the `confScoreDelta` array. Elements in the `confScoreDelta` array contain three pieces of data:

1. confidence scores as x-y coordinates
1. the number of matches exhibiting the confidence scores in (1)
1. keys for entity URI pairs of each recorded match

The listing below shows an example element of the `confScoreDelta` array, indicating that there are 3 matches exhibiting a confidence score of “0.951” in the first file, and “0.902” in the second file. The keys for entity URI pairs are: “4,4,” “13,12,” and “19,17.”

    ["0.951,0.902",3,"4,4|13,12|19,17"]

The keys are used for performing an AJAX call to the server to retrieve the URIs related to the given matches (this is the on-hover functionality for the scatterplot). The URIs are maintained on the server-side in two `ArrayList`s (one for source URIs and another for target URIs) which are stored as class variables in the `AlignmentFile` class.

The scatterplot renders the data by looping through the `confScoreDelta` array and displaying each confidence score pair as a point within the cartesian plane. When there are multiple matches exhibiting equal confidence scores, the implementation uses a “rainbow effect” that shows a maximum of five, increasingly faint, consecutive circles. This effect scales according to the largest quantity. In the above image, this is demonstrated in the upper right corner (where confidence scores are [1.0, 1.0]), and represents a maximum number of 62 matches. The below listing shows the `for` loop contained in prototype3.pde’s draw method which is responsible for iterating through the `confScoreDelta` array and rendering points on the graph.

    for (int i=0; i<confScoreDelta.length; i++) {
        String item = confScoreDelta[i][0];
        token = item.indexOf(",");
        leftScore = item.substring(0,token);
        rightScore = item.substring(token+1);
        xOffset = leftScore - lowerThreshold;
        yOffset = rightScore - lowerThreshold;
        xCoord = LEFT_BOUND + (xOffset/thresholdRange*widthInPixels);
        yCoord = BOTTOM_BOUND - (yOffset/thresholdRange*heightInPixels);
        quantity = confScoreDelta[i][1];
        ...
        // render the data
        if (quantity == 1) {
            ellipse(xCoord, yCoord, 4, 4);
        } else {
            ellipse(xCoord, yCoord, 4, 4);
            noStroke();
            alpha = 80;
            diameter = 15;
         /* Suppose maxQuantity == 500;           *
          * Quantity grouping = 500/5 => 100, so: *
          *     qty           diameter            *
          *     1               4 px              *
          *     2-100          15 px              *
          *     101-200        25 px              *
          *     201-300        35 px              *
          *     301-400        45 px              *
          *     401-500        55 px              */
            for (c=2; c<=quantity; c+=maxQuantity/5) {
                fill(colours.get(2), alpha);
                ellipse(xCoord, yCoord, diameter, diameter);
                diameter += 10;
                if (alpha <= 40) { alpha -= 10; }
                else { alpha -= 20; }
            }
            fill(colours.get(2));
            stroke(colours.get(2), 200);
        }
    }

#On-hover functionality

On-hover functionality is implemented in the scatterplot as an AJAX call to the server, and allows the user to view the source and target URIs for each match. The functionality is implemented in five steps:

1. The Processing file, prototype3.pde, retrieves the entity URI pair keys from the point being hovered over, and uses them in a call to a JavaScript function, `getMatches`.
1. The `getMatches` function, in script.js, formulates a query string from the match list (it concatenates a maximum of five instances), then sends an asynchronous “getMatches” request to the server.
1. The server’s `DataServlet` parses the query string, and uses the DataParser’s `getURIs` method to identify each source and target URI within the AlignmentFile’s `Entity1Pool` and `Entity2Pool`, respectively.
1. The `DataServlet` sends the URIs to the client; the `getMatches` function receives them and calls the Processing file’s `displayMatches` function.
1. The `displayMatches` function renders the URIs in the upper left corner of the canvas.

**See Also:** [Overview](/tgiunipero/silk-visualisations/wiki/Overview), [System Architecture](/tgiunipero/silk-visualisations/wiki/System-Architecture), [Evaluation](/tgiunipero/silk-visualisations/wiki/Evaluation), [Scalability](/tgiunipero/silk-visualisations/wiki/Scalability)