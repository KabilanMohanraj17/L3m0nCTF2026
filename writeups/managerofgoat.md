# Manager of Goat

### Official Challenge Writeup

**Category:** OSINT

### 1. Understanding the clues
The first step is to identify the person referred to as the GOAT of football. The description explicitly mentions Lionel Messi.
The next clue points towards his winter vacation destination: Chile.
Since Messi's club is Inter Miami, the destination of his return journey is Miami, USA.

### 2. Finding the date
The description mentions World Food Day. A quick search reveals that World Food Day is celebrated annually on **16 October**.
Combining the clues gives us the following investigation parameters:
- **Departure:** Santiago International Airport, Chile (SCL)
- **Destination:** Miami International Airport, USA (MIA)
- **Date:** 16 October 2026

### 3. Investigating through Plane Finder
Now that we have narrowed down the journey, the next step is to investigate the historical flight records.
Visit **Plane Finder**:
https://planefinder.net/
Use its historical playback or flight database features to investigate flights operating between Santiago and Miami on 16 October 2026.
The reference image provided with the challenge contains hidden metadata:
Extracting PNG text chunks from `messi flight.png` reveals:
`Messi the goat is going through the otherway DUDE!!! go ahead and help the manager in the correct platform`
pointing directly to flight tracking platforms (Plane Finder).

### 4. Extracting the aircraft details
Once the matching flight (LA542 / LAN542) has been identified, open its flight details on Plane Finder.
Look for the following information:
1. **Operator:** LATAM Chile (or LATAM)
2. **Aircraft Type:** Boeing 787-8
3. **Registration Code:** CC-BBB

These three details are required to construct the final flag.

### 5. Flag submission
Combine the retrieved information in the required order.

**Flag Format:**
`L3M0N{Operator_Aircrafttype_registrationcode}`

**Important:** Remove all hyphens (-) from the flag values before submitting.

- Operator: `LATAM Chile`
- Aircraft Type: `Boeing 787 8` (hyphen removed from Boeing 787-8)
- Registration Code: `CCBBB` (hyphen removed from CC-BBB)

**Final Flag:**
`L3M0N{LATAM_Boeing7878_CCBBB}`

And that's how the missing itinerary is recovered!
