The actigraphy code can be found [here](https://github.com/BrendonWatsonLab/Actigraphy). As of 5/14/2023, use the master branch.

Actigraphy requires the [develop branch of PhoWatsonCommonMatlab](https://github.com/BrendonWatsonLab/PhoWatsonCommonMatlab/tree/develop) to be downloaded as well.

***

Actigraphy Steps:


<details>
<summary> 1) BatchProcessVideoFileAnalyzer.m </summary>
<br>

BatchProcessVideoFileAnalyzer.m iterates over .mp4 video files produced by the behavioral box project, and creates an output  FoundVideoFiles.mat data file containing a list of video files and metadata about them. Next, it uses this list of found video files to loop through them and compute actigraphy data for each of them. This data is saved out to a video-specific actigraphy file (meaning 1 per video) in the actigraphy directory/bbID folder. It tries not to over-write previous results, and it stores a list of the videos that have been processed in a variable named all_videos_output_data stored in FoundVideoFiles.mat.

Estimated Runtime: ~1hr per 4hr video

</details>

<details>
<summary> 2) CombineActigraphyOutputResults.m </summary>
<br>

Loops over the per-video actigraphy produced in the previous stage to produce a concatenated actigraphy file named "MergedBoxActigraphyData_BB00.mat", where 00 is the BBID.
The result will be one actigraphy file per box. The structure of the output is similar to the form of the FoundVideoFiles.mat in terms of its variables, which it was inspired by.
The current boxes included in processing can be changed by setting the corresponding entry in "current_included_bbIDs" to true or false.
 
% Estimated Runtime: <10 minutes per box.


</details>


<details>
<summary>3) ProduceActigraphyFinalOutputTable.m
<br>
</details>
</details>
<details>
<summary>4) ProduceActigraphyFinalPutputPlots.m
<br>
</details>
</details>

