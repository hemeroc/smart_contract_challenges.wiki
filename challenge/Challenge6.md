# Challenge 6 - Zu früh gefreut

## Story

"Da ist ja der Mann der Stunde." 

Sie denken Sie träumen, als ihr Chef zusammen mit dem letzten großen Kunden, dessen Contract Sie überprüft haben, zu Ihnen ins Büro kommt. Die Flasche Sekt und drei Gläser springen Ihnen sofort ins Auge. 
"Gibt es etwas zu feiern?", fragen Sie leicht verwundert und stehen auf, um die Beiden angemessen zu grüßen. 

"Allerdings", antwortet Ihnen der Kunde: "Heute morgen wurde die 100.000te Wallet erstellt. Der Contract ist ein voller Erfolg." Sie können Ihren Ohren kaum trauen. "Deshalb dachten wir beide, man kann doch auf den großen Erfolg anstoßen." Ihr Chef öffnet mit einem lauten Knall die Sektflasche und schenkt Ihnen dreien ein, während der Kunde stolz den Contract an die Wand projeziert. 

"Auf den Contract!", ruft der begeisterte Kunde aus. Sie stoßen an. Ihre Lippen liegen schon am Rand des Glases, doch Ihre Augen bleiben an den Zeilen hängen. Ihre beiden Geschäftspatner trinken schon, doch sie erstarren. Das Glas fällt Ihnen aus der Hand, es zerspringt in 1000 Stücke und das Sprudelwasser verteilt sich auf dem Boden. 

"Hey! Was ist denn los!?", hören Sie die Stimmen der beiden, doch Sie laufen nur zu Ihrem Computer. 

"Mir ist ein Fehler unterlaufen wir müssen jetzt handeln bevor es jemand anderes macht!" Die verdutzten Geschäftsmänner kommen zu Ihrem Arbeitsplatz. 

"Aber ich dachte Sie hätten den Contract geprüft!", fragt der Kunde hysterisch nach. 

"Da ist mir etwas entgangen. Verzeihen Sie mir, aber ich darf keine Zeit verlieren!" 

Runde 6 beginnt.

## Source Code (gekürzt)

```javascript
contract WalletInterface{
    event Deposit(address indexed _sender, uint amount);
    event Withdraw(address indexed _sender, address indexed _beneficiary, uint amount);

    function withdraw(uint amount, address receiver) external;
    function deposit() external payable;
}

contract WalletBaseSoftwareVersion1 is WalletInterface {
    address public walletOwner;
    mapping(address => bool) public authorizedAddresses;


    modifier onlyWalletOwner(){
        require(msg.sender == walletOwner);
        _;
    }

    modifier onlyAuthorized() {
        require(msg.sender == walletOwner || authorizedAddresses[msg.sender]);
        _;
    }

    constructor() public {
        setOwner(msg.sender);
    }

    function setOwner(address _target){
        walletOwner = _target;
    }

    function deposit() payable external {
        emit Deposit(msg.sender, msg.value);
    }

    function withdraw(uint amount, address receiver) onlyAuthorized external {
        require(address(this).balance >= amount);
        receiver.transfer(amount);
        emit Withdraw(msg.sender, receiver, amount);
    }

    function setAuthorization(address _address, bool _value) onlyWalletOwner external {
        authorizedAddresses[_address] = _value;
    }
}

contract WalletClient is WalletInterface {
    address public walletOwner;
    mapping(address => bool) public authorizedAddresses;
    address public baseImplementation;
    address public updater;

    constructor(address _baseImplementation, address _updater) public {
        walletOwner = msg.sender;
        baseImplementation = _baseImplementation;
        updater = _updater;
    }

    function() payable external {
        if(!baseImplementation.delegatecall(msg.data)) {
          revert();
        }
    }

    function update(address _target) external {
        require(msg.sender == updater);
        baseImplementation = _target;
    }

}

```