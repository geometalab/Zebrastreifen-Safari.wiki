<html>
    <head>
        <meta charset="UTF-8">
        <title></title>
    </head>
    <body>
        <h4>/zebra/api/v1/crosswalks</h4>
        <table>
            <tr>
                <td>Path:</td>
                <td>/zebra/api/v1/crosswalks</td>
            </tr>
            <tr>
                <td>Description:</td>
                <td>Get the geopoints of all zebracrossings in OSM. It also provides all the OSM Data that we need.</td>
            </tr>
            <tr>
                <td>Parameters:</td>
                <td>
                    bounds - The area in which the needed zebracrossings are. There needs to be 4 numbers separated with a comma (W,N,E,S). (required)<br />
                    maxamount - The maximum amount of returned zebracrossings in the given bounds. (required)
                </td>
            </tr>
            <tr>
                <td>Remark:</td>
                <td>
                    If there are not 4 numbers in the bounds, or if one of the bound or the maxamount is not numeric, there will be a 404 error.<br />
                    There are 2 possible results. Clustered ones and normal zebracrossings.
                </td>
            </tr>
            <tr>
                <td>Result:</td>
                <td>
                    <table>
                        <tr>
                            <td>:</td>
                            <td>HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;type:</td>
                            <td>STRING</td>
                            <td>GeoJSON type.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;features:</td>
                            <td>ARRAY OF HASH</td>
                            <td>List of the zebracrossings.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type:</td>
                            <td>STRING</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;geometry:</td>
                            <td>HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type:</td>
                            <td>STRING</td>
                            <td>Geometry type.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coordinates:</td>
                            <td>ARRAY OF INT</td>
                            <td>List of the coordinates.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;properties (clustered):</td>
                            <td>HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;amount</td>
                            <td>INT</td>
                            <td>The amount of clustered zebracrossings in that point.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;properties (not clustered):</td>
                            <td>HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;osm_node_id:</td>
                            <td>INT</td>
                            <td>Node in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a>.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;status:</td>
                            <td>INT</td>
                            <td>Status of the zebracrossing.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has a traffic signal.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;island:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has an island.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;unmarked:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has no groundmarking.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;button_operated:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has a button to activate green phase.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sloped_curb:</td>
                            <td>STRING</td>
                            <td>"no", if both sides don't have a sloped curb<br />"one", if one siede has a sloped curb<br />"both", if both sides have a sloped curb.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tactile_paving:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has stone slabs with grooves to support blind people.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_vibration:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has a vibration mechanism during a green phase.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_sound:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has an acoustic response during a green phase.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rated:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing is active and rated.</td>
                        </tr>
                    </table>
                </td>
            </tr>
            <tr>
                <td>Example:</td>
                <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/crosswalks/bounds=645653.0466009867,5737186.598945498,1179986.6024087,6090234.492705669&maxamount=1" target="_blank">/zebra/api/v1/crosswalks/bounds=645653.0466009867,5737186.598945498,1179986.6024087,6090234.492705669&maxamount=1</a></td>
            </tr>
        </table>
        <h4>/zebra/api/v1/crosswalk</h4>
        <table>
            <tr>
                <td>Path:</td>
                <td>/zebra/api/v1/crosswalk</td>
            </tr>
            <tr>
                <td>Description:</td>
                <td>Get all details about a specific zebracrossing.</td>
            </tr>
            <tr>
                <td>Parameters:</td>
                <td>node -The OSM node of the zebracrossing.(required)</td>
            </tr>
            <tr>
                <td>Remark:</td>
                <td>If you search for an OSM node that isn't in our system, you will get a 404 error.</td>
            </tr>
            <tr>
                <td>Result:</td>
                <td>
                    <table>
                        <tr>
                            <td>:</td>
                            <td>HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;osm_node_id:</td>
                            <td>INT</td>
                            <td>Node in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a>.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;status:</td>
                            <td>INT</td>
                            <td>Status of the zebracrossing.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has a traffic signal.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;island:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has an island.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;unmarked:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has no groundmarking.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;button_operated:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has a button to activate green phase.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;sloped_curb:</td>
                            <td>STRING</td>
                            <td>"no", if both sides don't have a sloped curb<br />"one", if one siede has a sloped curb<br />"both", if both sides have a sloped curb.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;tactile_paving:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has stone slabs with grooves to support blind people.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_vibration:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has a vibration mechanism during a green phase.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_sound:</td>
                            <td>BOOLEAN</td>
                            <td>True if the zebracrossing has an acoustic response during a green phase.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;ratings:</td>
                            <td>ARRAY OF HASH</td>
                            <td>Shows all the ratings for this zebracrossing.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;spatial_clarity:</td>
                            <td>STRING</td>
                            <td>How good is the spatial clarity of this zebracrossing.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;illumination:</td>
                            <td>STRING</td>
                            <td>How good is this zebracrossing illuminated.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic:</td>
                            <td>STRING</td>
                            <td>How is traffic at this zebracrossing.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;image_weblink:</td>
                            <td>STRING/td>
                            <td>A link to an uploaded image of the zebracrossing.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;comment:</td>
                            <td>STRING</td>
                            <td>Additional information provided by the creator.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;username:</td>
                            <td>STRING</td>
                            <td>The username of the creator.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;last_changed:</td>
                            <td>STRING</td>
                            <td>Timestamp of when the rating has been changed the last time.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;creation_time:</td>
                            <td>STRING</td>
                            <td>Timestamp of when the zebracrossing has been rated.</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coordinates:</td>
                            <td>ARRAY OF INT</td>
                            <td>List of the coordinates.</td>
                        </tr>
                    </table>
                </td>
            </tr>
            <tr>
                <td>Example</td>
                <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/crosswalk/2777070509" target="_blank">/zebra/api/v1/crosswalk/2777070509</a> </td>
            </tr>
        </table>
        <h4>/zebra/api/v1/crossingbarchart</h4>
        <table>
            <tr>
                <td>Path:</td>
                <td>/zebra/api/v1/crossingbarchart</td>
            </tr>
            <tr>
                <td>Description:</td>
                <td>Get the amount of new zebracrossings in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a> for each week.</td>
            </tr>
            <tr>
                <td>Parameters:</td>
                <td>-</td>
            </tr>
            <tr>
                <td>Remark:</td>
                <td>The system only provides the latest ten weeks. If crossingbarchart is written wrong, there will be a 404 error</td>
            </tr>
            <tr>
                <td>Result:</td>
                <td>
                    <table>
                        <tr>
                            <td>:</td>
                            <td>ARRAY OF HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;week:</td>
                            <td>STRING</td>
                            <td>Shows the last date of the week (DD.MM.YYYY).</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;amount:</td>
                            <td>INT</td>
                            <td>Shows the amount of new zebracrossings in that week.</td>
                        </tr>
                    </table>
                </td>
            </tr>
            <tr>
                <td>Example</td>
                <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/crossingbarchart" target="_blank">/zebra/api/v1/crossingbarchart</a> </td>
            </tr>
        </table>
        <h4>/zebra/api/v1/crossinglinechart</h4>
        <table>
            <tr>
                <td>Path:</td>
                <td>/zebra/api/v1/crossinglinechart</td>
            </tr>
            <tr>
                <td>Description:</td>
                <td>Get the total amount of zebracrossings in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a> for each week.</td>
            </tr>
            <tr>
                <td>Parameters:</td>
                <td>-</td>
            </tr>
            <tr>
                <td>Remark:</td>
                <td>If crossinglinechart is written wrong, there will be 404 error</td>
            </tr>
            <tr>
                <td>Result:</td>
                <td>
                    <table>
                        <tr>
                            <td>:</td>
                            <td>ARRAY OF HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;week:</td>
                            <td>STRING</td>
                            <td>Shows the last date of the week (DD.MM.YYYY).</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;amount:</td>
                            <td>INT</td>
                            <td>Shows the total amount of zebracrossings in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a>.</td>
                        </tr>
                    </table>
                </td>
            </tr>
            <tr>
                <td>Example</td>
                <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/crossinglinechart" target="_blank">/zebra/api/v1/crossinglinechart</a> </td>
            </tr>
        </table>
        <h4>/zebra/api/v1/ratingbarchart</h4>
        <table>
            <tr>
                <td>Path:</td>
                <td>/zebra/api/v1/ratingbarchart</td>
            </tr>
            <tr>
                <td>Description:</td>
                <td>Get the amount of new ratings in our system for each week.</td>
            </tr>
            <tr>
                <td>Parameters:</td>
                <td>-</td>
            </tr>
            <tr>
                <td>Remark:</td>
                <td>The system only provides the latest ten weeks. If ratingbarchart is written wrong, there will be a 404 error</td>
            </tr>
            <tr>
                <td>Result:</td>
                <td>
                    <table>
                        <tr>
                            <td>:</td>
                            <td>ARRAY OF HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;week:</td>
                            <td>STRING</td>
                            <td>Shows the last date of the week (DD.MM.YYYY).</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;amount:</td>
                            <td>INT</td>
                            <td>Shows the amount of new ratings in that week.</td>
                        </tr>
                    </table>
                </td>
            </tr>
            <tr>
                <td>Example</td>
                <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/ratingbarchart" target="_blank">/zebra/api/v1/ratingbarchart</a> </td>
            </tr>
        </table>
        <h4>/zebra/api/v1/ratinglinechart</h4>
        <table>
            <tr>
                <td>Path:</td>
                <td>/zebra/api/v1/ratinglinechart</td>
            </tr>
            <tr>
                <td>Description:</td>
                <td>Get the total amount of ratings in our system for each week.</td>
            </tr>
            <tr>
                <td>Parameters:</td>
                <td>-</td>
            </tr>
            <tr>
                <td>Remark:</td>
                <td>If ratinglinechart is written wrong, there will be 404 error</td>
            </tr>
            <tr>
                <td>Result:</td>
                <td>
                    <table>
                        <tr>
                            <td>:</td>
                            <td>ARRAY OF HASH</td>
                            <td></td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;week:</td>
                            <td>STRING</td>
                            <td>Shows the last date of the week (DD.MM.YYYY).</td>
                        </tr>
                        <tr>
                            <td>&nbsp;&nbsp;&nbsp;&nbsp;amount:</td>
                            <td>INT</td>
                            <td>Shows the total amount of ratings in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a>.</td>
                        </tr>
                    </table>
                </td>
            </tr>
            <tr>
                <td>Example</td>
                <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/ratinglinechart" target="_blank">/zebra/api/v1/ratinglinechart</a> </td>
            </tr>
        </table>
    </body>
</html>