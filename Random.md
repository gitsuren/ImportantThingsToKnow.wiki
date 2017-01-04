/* START NEW HA CODE ****/
boolean belongsToValidationEnv =  helperService.doesDealBelongToValidationEnvironment(edn);
boolean isValidationEnv =  helperService.isValidationEnvironment();

if(isValidationEnv){
	if(belongsToValidationEnv){
		//do something
	}
}
else{
	if(!belongsToValidationEnv){
		//do something
	}
}
/*END NEW HA CODE ****/

@Autowired
private HelperService helperService;