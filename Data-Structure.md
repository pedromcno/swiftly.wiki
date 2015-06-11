EXAMPLE:

	banks: {
		COBA: {
			name: "Commerzbank",
			branches: [
				{name: "Filiale Berlin 1", bic: ["COBADEBBXXX"], code: ["10040000"]},
				{name: "CC SP", bic: ["COBADEFFXXX"], code: ["10040010"]},
				{name: "GF-B48", bic: ["COBADEFFXXX"], code: ["10040048"]}
			]
		}
	}

	codes: {
		10040000: [{bankID: COBA, branchID: 0}]
	}

FIND BANK BY BIC
- banks[COBA]

FIND BRANCHES BY BIC
- banks[COBA].findByBIC(COBADEFFXXX)
- [{name: "CC SP"},{name: "GF-B48"}]

FIND BANK BY CODE
- banks[codes.bankID]

FIND BRANCH BY CODE
- banks[codes.bankID].branches[codes.branchId]

FIND BICS BY CODE
- banks[codes.bankID].branches[codes.branchId].bic

FIND CODES BY BIC
- banks[COBA].findByBIC(COBADEFFXXX).code