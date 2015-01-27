XML Schema:


    <xs:schema version="1.0" xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified">
        <xs:element name="movies">
            <xs:complexType>
                <xs:sequence>
                    <xs:element name="movie" maxOccurs="unbounded">
                        <xs:complexType>
                            <xs:sequence>
                                <xs:element name="id" type="xs:integer"/>
                                <xs:element name="name" type="xs:string"/>
                                <xs:element name="description" type="xs:string"/>
                                <xs:element name="poster" type="xs:string"/>
                                <xs:element name="trailer" type="xs:string"/>
                                <xs:element name="show_date" type="xs:integer"/>
                                <xs:element name="length" type="xs:string"/>
                                <xs:element name="genre" type="xs:string"/>
                                <xs:element name="director" type="xs:string"/>
                                <xs:element name="actor" type="xs:string"/>
                                <xs:element name="age_restriction" type="xs:string"/>
                                <xs:element name="audio_type" type="xs:string"/>
                                <xs:element name="video_type" type="xs:string"/>
                                <xs:element name="sessions">
                                    <xs:complexType>
                                        <xs:sequence>
                                            <xs:element name="session" maxOccurs="unbounded">
                                                <xs:complexType>
                                                    <xs:sequence>
                                                        <xs:element name="id" type="xs:integer"/>
                                                        <xs:element name="show_time" type="xs:integer"/>
                                                        <xs:element name="theater">
                                                            <xs:complexType>
                                                                <xs:sequence>
                                                                    <xs:element name="cinema" type="xs:string"/>
                                                                    <xs:element name="name" type="xs:string"/>
                                                                    <xs:element name="description" type="xs:string"/>
                                                                    <xs:element name="city" type="xs:string"/>
                                                                    <xs:element name="address" type="xs:string"/>
                                                                    <xs:element name="map_link" type="xs:string"/>
                                                                    <xs:element name="image" type="xs:string"/>
                                                                </xs:sequence>
                                                            </xs:complexType>
                                                        </xs:element>
                                                    </xs:sequence>
                                                </xs:complexType>
                                            </xs:element>
                                        </xs:sequence>
                                    </xs:complexType>
                                </xs:element>
                            </xs:sequence>
                        </xs:complexType>
                    </xs:element>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
    </xs:schema>


Example XML response

    <movies
        xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
        xsi:noNamespaceSchemaLocation='file:/Users/dinhquangtrung/Google%20Drive/FPT%20University/8.%20Spring%202015/XML/Exercise/XMLXC/src/tests/data.xsd'>
        <movie>
            <id></id>
            <name></name>
            <description></description>
            <poster></poster>
            <trailer></trailer>
            <show_date></show_date>
            <length></length>
            <genre></genre>
            <director></director>
            <actor></actor>
            <age_restriction></age_restriction>
            <audio_type></audio_type>
            <video_type></video_type>
            <sessions>
                <session>
                    <id></id>
                    <show_time></show_time>
                    <theater>
                        <cinema></cinema>
                        <name></name>
                        <description></description>
                        <city></city>
                        <address></address>
                        <map_link></map_link>
                        <image></image>
                    </theater>
                </session>
                <session>
                    <id></id>
                    <show_time></show_time>
                    <theater>
                        <cinema></cinema>
                        <name></name>
                        <description></description>
                        <city></city>
                        <address></address>
                        <map_link></map_link>
                        <image></image>
                    </theater>
                </session>
                <session>
                    <id></id>
                    <show_time></show_time>
                    <theater>
                        <cinema></cinema>
                        <name></name>
                        <description></description>
                        <city></city>
                        <address></address>
                        <map_link></map_link>
                        <image></image>
                    </theater>
                </session>
            </sessions>
        </movie>
        <movie>
            <id></id>
            <name></name>
            <description></description>
            <poster></poster>
            <trailer></trailer>
            <show_date></show_date>
            <length></length>
            <genre></genre>
            <director></director>
            <actor></actor>
            <age_restriction></age_restriction>
            <audio_type></audio_type>
            <video_type></video_type>
            <sessions>
                <session>
                    <id></id>
                    <show_time></show_time>
                    <theater>
                        <cinema></cinema>
                        <name></name>
                        <description></description>
                        <city></city>
                        <address></address>
                        <map_link></map_link>
                        <image></image>
                    </theater>
                </session>
            </sessions>
        </movie>
        <movie>
            <id></id>
            <name></name>
            <description></description>
            <poster></poster>
            <trailer></trailer>
            <show_date></show_date>
            <length></length>
            <genre></genre>
            <director></director>
            <actor></actor>
            <age_restriction></age_restriction>
            <audio_type></audio_type>
            <video_type></video_type>
            <sessions>
                <session>
                    <id></id>
                    <show_time></show_time>
                    <theater>
                        <cinema></cinema>
                        <name></name>
                        <description></description>
                        <city></city>
                        <address></address>
                        <map_link></map_link>
                        <image></image>
                    </theater>
                </session>
            </sessions>
        </movie>

    </movies>