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

AISmessages
- supports all 26 standard AIS message types
- has no jar-dependencies beyond the JVM
- is 100% pure Java

## Sample usage code

AISmessages comes with three different classes to receive NMEA encapsulated AIS messages; one of them - the NMEAMessageSocketClient - demonstrates the simplicity:

    public class SocketDemoApp implements DecodedAISMessageHandler {
        public void handleMessageReceived(DecodedAISMessage message) {
                System.out.println("AIS: " + message);
        }

        public void runDemo() {
                try {
                        NMEAMessageSocketClient nmeaMessageHandler = new NMEAMessageSocketClient("207.7.148.216", 9009, this);
                        nmeaMessageHandler.run();
                } catch (UnknownHostException e) {
                        System.err.println("Unknown host: " + e.getMessage());
                } catch (IOException e) {
                        System.err.println("I/O error: " + e.getMessage());
                }
        }

        public static void main(String[] args) {
                SocketDemoApp demoApp = new SocketDemoApp();
                demoApp.runDemo();
        }
    }

## Credits

Credits go to Eric S. Raymond <esr@thyrsus.com> for producing valuable input to this work, in form of his AIVDM/AIVDO protocol decoding post [[http://gpsd.berlios.de/AIVDM.html]].

## Releases
1.00 Initial (download from https://github.com/downloads/tbsalling/aismessages/aismessages-1.00.jar)

## Known bugs

## Remaining work
- Javadoc
- JSON outputter

## Keywords
NMEA 0183, ITU 1371, ITU 1371.1, AIS, VDM, AIVDM, VDO, AIVDO, IMO.

