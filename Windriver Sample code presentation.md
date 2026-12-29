

# Windriver Sample code presentation 

Presenting - Logesh 

## Agenda 

- Introduction 



- Function – vxbPcibIoctl 

- Function – vxbPciProbe 

- Function – vxbPcibCfgRead 

- Function – vcbPcibAttach 

- Function - vcbPcibIntAssign 



## Introduction 

- `vxbPciGenericBridge - PCI bridge driver` 

- Hardware connecting two PCI buses 

- Software that manages devices behind the bridge 

## Function - vxbPcibIoctl 

LOCAL STATUS VxbPcibIoct1 

VXB_DEV_ID pDeV, VxBus device ID */ int cmd, command to list/add/remove child device * void * pArg pointer to store argument */ 

OK if the ioctl succeeds, or an errno if the ioctl fails or is not supported 



The MsI parent and rid ioctls should be forwarded up to the PcI host bridge or root complex driver rather than terminating them here. 

/* req: Vx7-A53-PsL-6457 if cmd VXBIODEVMSIPARENT cmd == VXBIODEVMSIRID) req: Vx7-A53-PsL-6459 /* req: Vx7-A53-PsL-6460 /* req: Vx7-A53-PSL-6461 return (VXB_DEV_IOCTL(vxbDevParent (pDev)， cmd， pArg)); /* req: Vx7-A53-PsL-6458 return (vxbPciBusIoctl (pDeV，cmd， pArg)); 

## Function - vxbPciProbe 

LOCAL STATUs VxbPcibProbe 

VXB DEV_ID pDeV f* vxBus device ID * 

A big integer value if the bridge driver is the generic one, otherwise ERROR 

UINT8 headerType: 

req: Vx7-A53-P5L-6442 

VXBPCIBUS CFGREAD (pDeV, PCI_CFG HEADER_TYPE, 1, headerType) : 



Test the header type byte for a PcI-Pci bridge or cardbus bridge header format. Pcie switches also fail under the PcI-PcI bridge header type. 

headerType &= PCI_HEADER_TYPEMASK: 

if ((headerTyPe == PCI_HEADER_TYPE_BRIDGE) (headerType == PCI_HEADER_PCI_CARDBUS) retUrn (MATCH_LEVEL): 

req: Vx7-A53-P5L-6443 

return ERROR: 

## Function - vxbPcibCfgRead 

LOCAL STATUS vxbPcibCfgRead 

OK, or ERROR if target specification or register is invalid 



> VXB DEV_ID pDev, /* vxBus device ID */ 

> PCI HARDWARE pPciDev, /* PcI device info */ UINT32 byteoffset, f* offset into PcI configuration space UINT32 width. /* transaction size in bytes */ void pData /* buffer that stores the data read */ req: Vx7-A53-PSL-6445 /* req: Vx7-A53-P5L-6446 return VXB_ PCI_CFG READ (vxbDevParent(pDev), pPciDev, byteoffset, width, pData): 

LOCAL STATUS vxbPcibAttach 

VXB_DEV_IDpDev/*VxBusdevice ID*/ 

PCI_ROoT_CHAIN * pPciRootChain = NULL; UINT8 bus = 0; #ifdef _WRS_CONFIG_PCIE_AER PCI_HARDWARE * pIvars = VxbDevIvarsGet **(** pDev); #endif/*_WRS_CONFIG_PCIE_AER*/ /* req: Vx7-A53-PSL-6463 */ pPciRootChain =(PCI_RooT_CHAIN*)VxbMemAlloc (sizeof(PCI_ROOT_CHAIN)): if（(pPciRootChain== NULL) /*req:Vx7-A53-PSL-6464*/ return ERROR; 

VxbDevSoftcSet (pDev, (void *)pPciRootChain):; 

VXB_PCI_BUS_CFG_READ(pDeV,PCI_CFG_SECONDARY_BUS, 1, bus); 

if (bus == 0) return oK; /* PCI-e Root Port AER capability init if exits*/ #ifdef vxbRpAerRegister(pDev); /*IntelXeonProcessorD-15oospecialregisterset* if（(vxbPcieDeVTypeGet(pDev）== PCI_EXP_TYPE_ROOT_PORT）& (pIvars->pciVendId==INTEL)) vxbPcieAerRpRegSet(pDev); #endif/*_WRS_CONFIG_PCIE_AER*/ 

# Function - vcbPcibAttach 

/*Probefor child devices onoursecondarybus. 

if (vxbPciBusAddDev (pDeV, bus) != OK) 

/*req:Vx7-A53-P5L-6465*/ vxbDevSoftcSet(pDeV, NULL); vxbMemFree(pPciRootChain); return ERROR; 

/* PCI-eRootPortAERcapabilityINTenableifexits*/ 

### This function attach gentric PCI bridge device OK if attach succeeds, otherwise ERROR 

#ifdef _WRS_CONFIG_PCIE_AER vxbPcieAerRpIntEnable(pDev); #endif /*_WRS_CONFIG_PCIE_AER */ 

return ok; 

LOCAL STATUS VxbPcibIntAssign 

VXB_DEV_ID pDeV, PCI_HARDWARE pciDev, int pin, UINT8 * irq, VXB_INTR_ENTRY pIntrEntry 

PCI_HARDWARE * pIVarS; PCI_ROOT_CHAIN * pSoftC STATUS r: pIvars = vxbDevIvarsGet (pDev):; pSoftc = vxbDevSoftcGet (pDev); 

* To support Mp table described devices beyond the root bridge * bus (bus o), we add this lookup prior to pin swizzling. 

r = VXB_PCI_INT_ASSIGN (pSoftc->pRootDeV, pciDeV, pin, irq, pIntrEntry); if (r == OK) return oK; /*Apply the PcI bridge swizzleto the pinnumber. 

# Function - vcbPcibIntAssign 

( + ( % (d-d + ( - ))))(I) = d 

VXB_PCI_INT_ASSIGN (pSoftc->pRootDeV, pciDeV, pin, irq,pintrEntry): 

if (r = OK) return oKj 

r = VXB_PCI_INT_ASSIGN (vxbDevParent (pDev), pIvarS, pin, irq, pIntrEntry); 

This function assigns a legacy INTx interrupt for a PCI device, based on its interrupt pin number. OK, or ERROR if assignment failed 

return (r): 

#endif !WRS_CONFIGCERT 



Thank you 

