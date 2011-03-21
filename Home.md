# Welcome to the aismessages wiki!

## Intro
AISmessages is a simple Java jar utility to decode AIS messages in NMEA format to machine-readable form. I.e. it converts messages like these:

    !AIVDM,1,1,,A,18UG;P0012G?Uq4EdHa=c;7@051@,0*53
    !AIVDM,1,1,,A,Dh3Ovk0nIN>4,0*38

into Java objects with easily accessible properties, like this one:

    public class PositionReport extends DecodedAISMessage {
        ...
        public final NavigationStatus getNavigationStatus() { ... }
        public final Integer getRateOfTurn() { ... }
        public final Float getSpeedOverGround() { ... }
        public final Float getLatitude() { ... }
        public final Float getLongitude() { ... }
        ...
    }

Take a look at the two files in src/main/java/dk/tbsalling/aismessages/demoapps/ for two very simple demo applications. One of which can connect to a TCP/IP socket and receive and decode messages from there.

## Sample usage code

## Releases
1.00 Initial (download from https://github.com/downloads/tbsalling/aismessages/aismessages-1.00.jar)

## Known bugs

## Remaining work
- Javadoc
- JSON outputter


