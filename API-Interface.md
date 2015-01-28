API:
- `/getMovies&city={city}`: return all movies which have sessions in `{city}`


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
                                                        <xs:element name="movie" type="xs:string"/>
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