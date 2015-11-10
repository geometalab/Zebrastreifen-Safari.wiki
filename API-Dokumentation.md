<h4>/zebra/api/v1/crosswalks</h4>
<table>
    <tr>
        <td>Path:</td>
        <td>/zebra/api/v1/crosswalks</td>
    </tr>
    <tr>
        <td>Description:</td>
        <td>Get the geopoints of all zebracrossings which we added to our system. It also provides all the OSM Data that we need</td>
    </tr>
    <tr>
        <td>Parameters:</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Remark:</td>
        <td>If crosswalks is written wrong, there will be an error message in JSON format</td>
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
                    <td>GeoJSON type</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;features:</td>
                    <td>ARRAY OF HASH</td>
                    <td>List of the zebracrossings</td>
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
                    <td>Geometry type</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coordinates:</td>
                    <td>ARRAY OF INT</td>
                    <td>List of the coordinates</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;properties:</td>
                    <td>HASH</td>
                    <td></td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;osm_node_id:</td>
                    <td>INT</td>
                    <td>Node in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a></td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;status:</td>
                    <td>INT</td>
                    <td>Status of the zebracrossing</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has a traffic signal</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;island:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has an island</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;unmarked:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has no groundmarking</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;button_operated:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has a button to activate green phase</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sloped_curb:</td>
                    <td>STRING</td>
                    <td>"no", if both sides don't have a sloped curb<br />"one", if one siede has a sloped curb<br />"both", if both sides have a sloped curb</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tactile_paving:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has stone slabs with grooves to support blind people</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_vibration:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has a vibration mechanism during a green phase</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_sound:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has an acoustic response during a green phase</td>
                </tr>
            </table>
        </td>
    </tr>
    <tr>
        <td>Beispiel:</td>
        <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/crosswalks" target="_blank">/zebra/api/v1/crosswalks</a></td>
    </tr>
</table>

<h4>/zebra/api/v1/linechart</h4>
<table>
    <tr>
        <td>Path:</td>
        <td>/zebra/api/v1/linechart</td>
    </tr>
    <tr>
        <td>Description:</td>
        <td>Get the total amount of zebracrossings in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a> for each week</td>
    </tr>
    <tr>
        <td>Parameters:</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Remark:</td>
        <td>If linechart is written wrong, there will be an error message in JSON format</td>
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
                    <td>Shows the last date of the week (YYYY-MM-DD)</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;amount:</td>
                    <td>INT</td>
                    <td>Shows the total amount of zebracrossings in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a></td>
                </tr>
            </table>
        </td>
    </tr>
    <tr>
        <td>Beispiel</td>
        <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/linechart" target="_blank">/zebra/api/v1/linechart</a> </td>
    </tr>
</table>

<h4>/zebra/api/v1/barchart</h4>
<table>
    <tr>
        <td>Path:</td>
        <td>/zebra/api/v1/barchart</td>
    </tr>
    <tr>
        <td>Description:</td>
        <td>Get the amount of new zebracrossings in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a> for each week</td>
    </tr>
    <tr>
        <td>Parameters:</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Remark:</td>
        <td>The system only provides the latest ten weeks. If barchart is written wrong, there will be an error message in JSON format</td>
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
                    <td>Shows the last date of the week (YYYY-MM-DD)</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;amount:</td>
                    <td>INT</td>
                    <td>Shows the amount of new zebracrossings in that week</td>
                </tr>
            </table>
        </td>
    </tr>
    <tr>
        <td>Beispiel</td>
        <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/barchart" target="_blank">/zebra/api/v1/barchart</a> </td>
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
        <td>If you search for an OSM node that isn't in our system, you will get an error message in JSON format</td>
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
                    <td>Node in <a href="http://www.openstreetmap.org/" target="_blank">osm.org</a></td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;status:</td>
                    <td>INT</td>
                    <td>Status of the zebracrossing</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;osm:</td>
                    <td>HASH</td>
                    <td>Status of the zebracrossing</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has a traffic signal</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;island:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has an island</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;unmarked:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has no groundmarking</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;button_operated:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has a button to activate green phase</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sloped_curb:</td>
                    <td>STRING</td>
                    <td>"no", if both sides don't have a sloped curb<br />"one", if one siede has a sloped curb<br />"both", if both sides have a sloped curb</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tactile_paving:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has stone slabs with grooves to support blind people</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_vibration:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has a vibration mechanism during a green phase</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic_signals_sound:</td>
                    <td>BOOLEAN</td>
                    <td>True if the zebracrossing has an acoustic response during a green phase</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;ratings:</td>
                    <td>ARRAY OF HASH</td>
                    <td>Shows all the ratings for this zebracrossing</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;spatial_clarity:</td>
                    <td>STRING</td>
                    <td>How good is the spatial clarity of this zebracrossing</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;illumination:</td>
                    <td>STRING</td>
                    <td>How good is this zebracrossing illuminated</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;traffic:</td>
                    <td>STRING</td>
                    <td>How is traffic at this zebracrossing</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;image_weblink:</td>
                    <td>STRING/td>
                    <td>A link to an uploaded image of the zebracrossing</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;comment:</td>
                    <td>STRING</td>
                    <td>Additional information provided by the creator</td>
                </tr>
                <tr>
                    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;username:</td>
                    <td>STRING</td>
                    <td>The username of the creator</td>
                </tr>
            </table>
        </td>
    </tr>
    <tr>
        <td>Beispiel</td>
        <td><a href="http://sifsv-80047.hsr.ch/zebra/api/v1/crosswalk/3011400408" target="_blank">/zebra/api/v1/crosswalk/3011400408</a> </td>
    </tr>
</table>