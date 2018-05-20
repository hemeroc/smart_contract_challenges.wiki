# Challenge 7 - Endspurt

## Story

Schlamm, laute Musik und der Geschmack von Bier. Sie erinnern sich an Ihr letztes Festival als wäre es gestern gewesen, als Sie von dem neuen, großen Bier-Festival Auftrag Wind bekommen - endlich mal wieder etwas nach Ihrem Geschmack, das Sie an alte Zeiten erinnernt. Euphorisch gehen Sie an Ihren Arbeitsplatz, doch gleich gegenüber können Sie es genau hören: "Ist das nicht wahnsinn! Endlich traut er mir mehr zu! Und dann noch bei so etwas großem, wie einem Festival!" Der Auftrag sollte nicht der Ihre sein. Seit Ihrem letzten Fehltritt scheint Ihr Chef einfach Vertrauen in Sie verloren zu haben. "So ein Mist!", denken Sie, wobei Ihnen sofort wieder Gedanken an Ihre frühern Festivals ins Gedächtnis kommen. 

Zwei Wochen später ist die erste Version des Vertages von Ihrem Kollegen fertig gestellt. Sie schauen Ihm neugierig über die Schulter. "Na, wie läufts damit?", fragen Sie aus Höflichkeit. Ihr Kollege beginnt zu erzählen und erzählen, doch Ihre Augen hängen an dem Code. In Ihrem geschwächten Ego müssen Sie zugeben: Alles sieht gut aus. "...und nach dem letzten Review, sollte der Vertag planmäßig morgen Früh online gehen." Sie lächeln und wollen Ihrem Kollegen schon gratulieren, als Ihr Blick noch einmal am Bildschirm hängen bleibt. 

"Wusste ich's doch!", rufen Sie plötzlich aus, darin bestätigt, dass Sie doch der Beste auf Ihrem Gebiet sind. Sie räuspern Sich und erklären Ihrem verdutzten Kollegen: "Der Vertrag hat ein massives Problem." 

Runde 7 beginnt.

## Source Code (gekürzt)

```javascript
library SafeMath {
    function sub(uint256 a, uint256 b) internal pure returns (uint256) {
        assert(b <= a);
        return a - b;
    }
    function add(uint256 a, uint256 b) internal pure returns (uint256 c) {
        c = a + b;
        assert(c >= a);
        return c;
    }
}

interface ArtistCompany {
    function name() view external returns (bytes32);
    function gage() view external returns (uint);
}

contract AnnualBeerFestival {
    uint public minGagePerArtist;
    uint public maxGagePerArtist;
    uint public usedGage;
    bool public over;
    mapping(address => Artist) public registeredArtists;

    event artistRegistered(address addr, bytes32 name, uint gage);
    event artistUnregistered(address addr, bytes32 name, uint gage);
    event payoutOccured(address addr, bytes32 name, uint gage);

    struct Artist {
        bytes32 name;
        uint gage;
    }

    modifier notOver(){
        require(!over);
        _;
    }
    modifier isOver(){
        require(over);
        _;
    }
    modifier isRegisteredArtist(){
        require(registeredArtists[msg.sender].gage != 0);
        _;
    }

    constructor(uint _minGagePerArtist, uint _maxGagePerArtist) public payable {
        minGagePerArtist = _minGagePerArtist;
        maxGagePerArtist = _maxGagePerArtist;
        usedGage = 1 ether;
    }

    function registerArtist() public notOver {
        ArtistCompany comp = ArtistCompany(msg.sender);

        require(registeredArtists[msg.sender].gage == 0);
        require(comp.gage() >= minGagePerArtist);
        require(comp.gage() <= maxGagePerArtist);
        require(comp.gage() <= (address(this).balance - usedGage));

        registeredArtists[msg.sender].name = comp.name();
        registeredArtists[msg.sender].gage = comp.gage();

        usedGage = SafeMath.add(usedGage, registeredArtists[msg.sender].gage);

        emit artistRegistered(msg.sender, registeredArtists[msg.sender].name, registeredArtists[msg.sender].gage);
    }

    function unregisterArtist() public notOver isRegisteredArtist {
        uint gage = registeredArtists[msg.sender].gage;
        bytes32 name = registeredArtists[msg.sender].name;

        usedGage = SafeMath.sub(usedGage, gage);
        delete registeredArtists[msg.sender];

        emit artistUnregistered(msg.sender, name, gage);
    }

    function setState(bool _newState) public {
        over = _newState;
    }

    function payout() public isOver isRegisteredArtist {
        uint gage = registeredArtists[msg.sender].gage;
        bytes32 name = registeredArtists[msg.sender].name;
        delete registeredArtists[msg.sender];
        msg.sender.transfer(gage);

        emit payoutOccured(msg.sender, name, gage);
    }
}
```