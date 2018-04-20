This is a technical FAQ arround PayZen payment plugin for Magento 2. It tries to give simple reponses for frequently asked questions to make the plugin customizable for some specific merchant needs.


# How to send extra parameters (vads_ext_info_*) to payment gateway ?

You can do so :
1. Edit file `app/code/Lyranetwork/Payzen/Model/Method/Payzen.php`.
2. Add code below to getFormFields() function before code `$paramsToLog = $this->payzenRequest->getRequestFieldsArray(true);` for example : 
`$this->payzenRequest->addExtInfo('nom_du_param', 'valeur du param');  // nom_du_param sans mettre vads_ext_info_`