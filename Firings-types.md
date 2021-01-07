The firing determine what kind of Statechange is processed. While the firing states where used in Stoolbox (the layer 2 solution used when GET was running on the ETH network), the site kept using firings in the code. The following firing types are available :

* 0: Ticket created
* 1: Ticket blocked (REMOVEDINNFTRelease)
* 2: Ticket sold in the primary market
* 3: Ticket sold in secondary market
* 4: Ticket bought back (REMOVEDINNFTRelease)
* 5: Ticket cancelled (REMOVEDINNFTRelease)
* 6: Ticket put for sale
* 7: No Show (REMOVEDINNFTRelease)
* 8: Not resold (REMOVEDINNFTRelease)
* 9: Not sold in primary market (REMOVEDINNFTRelease)
* 10: Not sold in secondary market (REMOVEDINNFTRelease)
* 11: Ticket scanned
* 12: Show over (REMOVEDINNFTRelease)
* 13: Ticket unblocked

Special firing types:
* 999: Faulty firing, used when the previous hash couldn't be found in v1