## How to add a new claim and include it in JWT token
For storing additional user attribute in the B2C active directory, a new claim (extension) must be declared, exposed, created and populated by taking these steps.
### Update Policy templates
1. Open `Xe/Infrastructure/B2C/CustomPolicy/SignInFlowTemplate/TRUSTFRAMEWORKEXTENSIONS.xml`
2. Add a new ClaimType to BuildingBlocks/ClaimsSchema section.  The claim name must be prefixed by **"extension_"** like this:  
```xml
<ClaimType Id="extension_trials">  
    <DisplayName>extension_trials</DisplayName>
    <DataType>string</DataType>
    <UserHelpText></UserHelpText>
    <UserInputType>TextBox</UserInputType>
</ClaimType>
```
3. Add the new claim to output claims of technical profiles AAD-Common and AAD-UserReadUsingAlternativeSecurityId
```xml
<TechnicalProfile Id="AAD-Common">
   ...
   <OutputClaims>
     <OutputClaim ClaimTypeReferenceId="extension_trials" />
   </OutputClaims>
   ...
</TechnicalProfile>
```
4. Open `Xe/Infrastructure/B2C/CustomPolicy/SignInFlowTemplate/SIGNUP_SIGNIN.xml`
5. Add the new claim to output claims of technical profile PolicyProfile. This change is required to include the claim in the B2C JWT token.
```xml
<TechnicalProfile Id="PolicyProfile">
   ...
   <Protocol Name="OpenIdConnect" />
   <OutputClaims>
     <OutputClaim ClaimTypeReferenceId="extension_trials" />
   </OutputClaims>
   ...
</TechnicalProfile>
```
#### Update Deployment Scripts
6. Open `Xe/Infrastructure/B2C/DeploymentScripts/CreateClaims.ps1`
7. Add a new claim object and convert it to json like this: 
```powershell
$trials = @{name = "trials"; dataType = "String"; targetObjects = @("User") } | ConvertTo-Json
```
8. Add a new line for calling the Graph API to create the new claim in B2C AD. If the claim already exists at the target AD, an exception will be thrown which should be caught and ignored as in this example:
```powershell
try { $response = Invoke-RestMethod -Uri $graphuri -Method Post -Body $trials -Headers $headers -ContentType "application/json" } 
catch { Write-ExceptionDetail }
```
9. Commit the changes and run the b2c deployment pipeline
#### Update the B2C Sync Process
10. Open Xe Azure Functions solution in Visual Studio
11. Open `Xe/Server/IC.Xe.AppServices/Constants/ClaimNames.cs`
12. Define the new claim by adding a new static property for it to the `ClaimNames` class
```csharp
public static string Trials => ClaimNamePrefix + "trials";
```
13. Open `Xe/Server/IC.Xe.AppServices/Sync/B2cSyncService.cs`
14. Find AddClaims method and add a line to set the Claim value
```csharp
claims.Add(GetClaimFullName(ClaimNames.Trials), "[Replace with the new claim value]");
```
15. Commit the changes and deploy the Xe Functions to the target environment

## How to add a new claim and include it in JWT token
For storing additional user attribute in the B2C active directory, a new claim (extension) must be declared, exposed, created and populated by taking these steps.
### Update Policy templates
1. Open `Xe/Infrastructure/B2C/CustomPolicy/SignInFlowTemplate/TRUSTFRAMEWORKEXTENSIONS.xml`
2. Add a new ClaimType to BuildingBlocks/ClaimsSchema section.  The claim name must be prefixed by **"extension_"** like this:  
```xml
<ClaimType Id="extension_trials">  
    <DisplayName>extension_trials</DisplayName>
    <DataType>string</DataType>
    <UserHelpText></UserHelpText>
    <UserInputType>TextBox</UserInputType>
</ClaimType>
```
3. Add the new claim to output claims of technical profiles AAD-Common and AAD-UserReadUsingAlternativeSecurityId
```xml
<TechnicalProfile Id="AAD-Common">
   ...
   <OutputClaims>
     <OutputClaim ClaimTypeReferenceId="extension_trials" />
   </OutputClaims>
   ...
</TechnicalProfile>
```
4. Open `Xe/Infrastructure/B2C/CustomPolicy/SignInFlowTemplate/SIGNUP_SIGNIN.xml`
5. Add the new claim to output claims of technical profile PolicyProfile. This change is required to include the claim in the B2C JWT token.
```xml
<TechnicalProfile Id="PolicyProfile">
   ...
   <Protocol Name="OpenIdConnect" />
   <OutputClaims>
     <OutputClaim ClaimTypeReferenceId="extension_trials" />
   </OutputClaims>
   ...
</TechnicalProfile>
```
#### Update Deployment Scripts
6. Open `Xe/Infrastructure/B2C/DeploymentScripts/CreateClaims.ps1`
7. Add a new claim object and convert it to json like this: 
```powershell
$trials = @{name = "trials"; dataType = "String"; targetObjects = @("User") } | ConvertTo-Json
```
8. Add a new line for calling the Graph API to create the new claim in B2C AD. If the claim already exists at the target AD, an exception will be thrown which should be caught and ignored as in this example:
```powershell
try { $response = Invoke-RestMethod -Uri $graphuri -Method Post -Body $trials -Headers $headers -ContentType "application/json" } 
catch { Write-ExceptionDetail }
```
9. Commit the changes and run the b2c deployment pipeline
#### Update the B2C Sync Process
10. Open Xe Azure Functions solution in Visual Studio
11. Open `Xe/Server/IC.Xe.AppServices/Constants/ClaimNames.cs`
12. Define the new claim by adding a new static property for it to the `ClaimNames` class
```csharp
public static string Trials => ClaimNamePrefix + "trials";
```
13. Open `Xe/Server/IC.Xe.AppServices/Sync/B2cSyncService.cs`
14. Find AddClaims method and add a line to set the Claim value
```csharp
claims.Add(GetClaimFullName(ClaimNames.Trials), "[Replace with the new claim value]");
```
15. Commit the changes and deploy the Xe Functions to the target environment

## How to add another SAML2 Provider
The quickest way to add a new SAML identity provider is to copy and modify one of the existing Saml providers. In this example, the Exostar settings are copied to add SecureAuth as a new provider.
#### Update Policy Files
1. Open `Xe/Infrastructure/B2C/CustomPolicy/SignInFlowTemplate/TRUSTFRAMEWORKEXTENSIONS.xml`
2. Find the Exostar claims provider node
3. Duplicate the entire Exostar claims provider node
4. Update DisplayName and Description elements by name of the new SAML provider
5. Rename the technical profile id and its parameters like this:
   - `exostar-technical-profile` -> `secureauth-technical-profile`
   - `param_exostar_MessageSigningKeyContainer` -> `param_secureauth_MessageSigningKeyContainer`
   - `param_exostar_IdentityProvider` -> `param_secureauth_IdentityProvider`
6. In the OutputClaims section, map the SAML provider claims (`PartnerClaimType`) to B2C claims(`ClaimTypeReferenceId`). Use the SAML provider specification or its sample authentication response to figure out the mappings.
   - Map the issuerUserId to the claim by which the Saml provider returns the username. In most cases, it should be "sub", but this example maps it to the upn claim ([IdStub](https://idstub.innovocommerce.com) Type field).
   - Map the tenantId to the claim by which the SAML provider returns the tenant id. In most cases, it should be `tid`.

Here is how the new ClaimsProvider should look like after applying the updates:
```xml
<ClaimsProvider>
	<DisplayName>Secure Auth</DisplayName>
	<TechnicalProfiles>
		<TechnicalProfile Id="secureauth-technical-profile">
			<DisplayName>Sign in with Secure Auth</DisplayName>
			<Description>Login with Secure Auth SAML Idp</Description>
			<Protocol Name="SAML2" />
			<Metadata>
				<Item Key="PartnerEntity">param_secureauth_MetadataUrl</Item>
				<Item Key="WantsSignedAssertions">false</Item>
			</Metadata>
			<CryptographicKeys>
				<Key Id="SamlMessageSigning" StorageReferenceId="param_secureauth_MessageSigningKeyContainer" />
			</CryptographicKeys>
			<OutputClaims>
				<OutputClaim ClaimTypeReferenceId="issuerUserId" PartnerClaimType="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn" />
				<OutputClaim ClaimTypeReferenceId="tenantId" PartnerClaimType="tid" />
				<OutputClaim ClaimTypeReferenceId="authenticationSource" DefaultValue="socialIdpAuthentication" AlwaysUseDefaultValue="true" />
				<OutputClaim ClaimTypeReferenceId="identityProvider" DefaultValue="param_secureauth_IdentityProvider" />
			</OutputClaims>
			<OutputClaimsTransformations>
				<OutputClaimsTransformation ReferenceId="CreateAlternativeSecurityId" />
				<OutputClaimsTransformation ReferenceId="CreateSubjectClaimFromAlternativeSecurityId" />
			</OutputClaimsTransformations>
		</TechnicalProfile>
	</TechnicalProfiles>
</ClaimsProvider>
```
8. Find UserJourney section
9. Add new ClaimsProviderSelection to the first OrchestrationStep to list the new provider in the sign-in screen as an authenticator option. The value of the `TargetClaimsExchangeId `can be any name.
10. Add a new ClaimExchange element to the second OrchestrationSetp. This maps the new selection of the previous step to its corresponding technical profile. The id must be the same as the name in the previous step and TechnicalProfileReferenceId must be the same as the technical profile id in step 5.

The modified parts of the UserJorneys section should look like this:

```XML
<UserJourneys>
	<UserJourney Id="CustomSignUpOrSignIn">
		<OrchestrationSteps>
			<OrchestrationStep Order="1" Type="CombinedSignInAndSignUp" ContentDefinitionReferenceId="api.signuporsignin">
				<ClaimsProviderSelections>
                                        ...
					<ClaimsProviderSelection TargetClaimsExchangeId="SecureAuthExchange" />
					...
				</ClaimsProviderSelections>
			</OrchestrationStep>
			<OrchestrationStep Order="2" Type="ClaimsExchange">
				<ClaimsExchanges>
					...
					<ClaimsExchange Id="SecureAuthExchange" TechnicalProfileReferenceId="secureauth-technical-profile" />
					...
				</ClaimsExchanges>
			</OrchestrationStep>
			...
	</UserJourney>
</UserJourneys>
```
#### Update Deployment Scripts
11. Open `Xe/Infrastructure/B2C/azure-pipelines.yml`
12. Add three new parameters and set their values according to the new SAML provider. These parameter names must be exactly the same as the ones in step 5. 
    - The `MetadataUrl `must be publicly accessible providing the SAML description. 
    - Set the `IdentitProvider` to the unique name of the provider. Combination of the identity provider name and the username is used at the sign-in time to lookup the user's record in B2C active directory.
    - Set the `MessageSigningKeyContainer` to B2C_1A_SAMLSigningCert. This identifies what certificate to be used for signing the exchanged messages between B2C and the SAML Provider. Setting up the certificate container is handled by the deployment pipeline scripts. 
```yaml
param_secureauth_MetadataUrl: https://raw.githubusercontent.com/innovocommerce/stub/main/metadata
param_secureauth_IdentityProvider: idstub.innovocommerce.com
param_secureauth_MessageSigningKeyContainer: B2C_1A_SAMLSigningCert
```
13. Commit the changes and run the deployment pipeline.

## How to add another OpenIdConnect Provider
The quickest way to add a new OpenIdConnect identity provider is to copy and modify one of the existing Saml providers. In this example, the Heidi settings are copied to add Office 365 as a new provider.
#### Update Policy Files
1. Open `Xe/Infrastructure/B2C/CustomPolicy/SignInFlowTemplate/TRUSTFRAMEWORKEXTENSIONS.xml`
2. Find the Heidi claims provider node
3. Duplicate the entire Heidi claims provider node
4. Update DisplayName and Description elements by name of the new OpenIdConnect provider
5. Rename the technical profile id and it's parameters like this:
   - `Heidi 1-technical-profile` -> `Office 365-technical-profile`
   - `param_heidi_1_ClientSecretContainer` -> `param_office365_ClientSecretContainer`
   - `param_heidi_1_MetadataUrl` -> `param_office365_IdentityProvider`
6. In the OutputClaims section, map the OpenIdConnect provider claims (`PartnerClaimType`) to B2C claims(`ClaimTypeReferenceId`). Use the OpenIdConnect provider specification or its sample authentication response to figure out the mappings.
   - Map the issuerUserId to the claim by which the OpenIdConnect provider returns the username. In most cases, it should be "sub", but in this example maps it to the email claim ????????([IdStub](https://idstub.innovocommerce.com) Type field).
   - Map the tenantId to the claim by which the OpenIdConnect provider returns the tenant id. In most cases, it should be `tid`.

Here is how the new ClaimsProvider should look like after applying the updates:
```xml
<ClaimsProvider>
         <DisplayName>Office 365</DisplayName>
	 <TechnicalProfiles>
		<TechnicalProfile Id="AADCommon-OpenIdConnect">
			<DisplayName>Sign in with Office 365</DisplayName>
			<Description>Login with your Office 365 account</Description>
			<Protocol Name="OpenIdConnect"/>
			<Metadata>
			<!--<Item Key="METADATA">https://login.microsoftonline.com/f1f96ad5-cdb1-40e2-b0a5-e6705bc90d10/v2.0/.well-known/openid-configuration</Item>-->
			<Item Key="METADATA">param_office365_MetadataUrl</Item>
			<!-- Web Application Client ID -->
			<Item Key="client_id">param_WebAppClientId</Item>
			<Item Key="response_types">code</Item>
			<Item Key="scope">openid profile email</Item>
			<Item Key="response_mode">form_post</Item>
			<Item Key="HttpBinding">POST</Item>
			<Item Key="UsePolicyInRedirectUri">false</Item>
			<Item Key="DiscoverMetadataByTokenIssuer">true</Item>
			<!-- The key below allows you to specify each of the Azure AD tenants that can be used to sign in. Update the GUIDs below for each tenant. -->
			<!--<Item Key="ValidTokenIssuerPrefixes">https://login.microsoftonline.com/0e7d54f6-6d83-438e-9ebf-4af4ac279032,https://login.microsoftonline.com/f1f96ad5-cdb1-40e2-b0a5-e6705bc90d10</Item>-->
			<!-- The commented key below specifies that users from any tenant can sign-in. Uncomment if you would like anyone with an Azure AD account to be able to sign in. -->
			<Item Key="ValidTokenIssuerPrefixes">https://login.microsoftonline.com/</Item>
			 </Metadata>
				<CryptographicKeys>
						<Key Id="client_secret" StorageReferenceId="param_office365_ClientSecretContainer"/>
				</CryptographicKeys>
				<OutputClaims>
					<OutputClaim ClaimTypeReferenceId="issuerUserId" PartnerClaimType="email"/>
					<OutputClaim ClaimTypeReferenceId="tenantId" PartnerClaimType="tid"/>
					<OutputClaim ClaimTypeReferenceId="authenticationSource" DefaultValue="socialIdpAuthentication" AlwaysUseDefaultValue="true" />
					<OutputClaim ClaimTypeReferenceId="identityProvider" PartnerClaimType="iss" />
				</OutputClaims>
				 <OutputClaimsTransformations>
					        <OutputClaimsTransformation ReferenceId="CreateRandomUPNUserName"/>
						<OutputClaimsTransformation ReferenceId="CreateUserPrincipalName"/>
						<OutputClaimsTransformation ReferenceId="CreateAlternativeSecurityId"/>
						<OutputClaimsTransformation ReferenceId="CreateSubjectClaimFromAlternativeSecurityId"/>
			 </OutputClaimsTransformations>
		    <UseTechnicalProfileForSessionManagement ReferenceId="SM-SocialLogin"/>
		</TechnicalProfile>
	</TechnicalProfiles>
</ClaimsProvider>
```
8. Find UserJourney section
9. Add new ClaimsProviderSelection to the first OrchestrationStep to list the new provider in the sign-in screen as an authenticator option. The value of the `TargetClaimsExchangeId `can be any name.
10. Add new ClaimExchange element to the second OrchestrationSetp. This maps the new selection of the previous step to its corresponding technical profile. The id must be the same as the name in the previous step and TechnicalProfileReferenceId must be the same as technical profile id in step 5.

The modified parts of the UserJorneys section should look like this:

```XML
<UserJourneys>
	<UserJourney Id="CustomSignUpOrSignIn">
		<OrchestrationSteps>
			<OrchestrationStep Order="1" Type="CombinedSignInAndSignUp" ContentDefinitionReferenceId="api.signuporsignin">
				<ClaimsProviderSelections>
                                        ...
					<ClaimsProviderSelection TargetClaimsExchangeId="AzureADCommonExchange" />
					...
				</ClaimsProviderSelections>
			</OrchestrationStep>
			<OrchestrationStep Order="2" Type="ClaimsExchange">
				<ClaimsExchanges>
					...
					<ClaimsExchange Id="AzureADCommonExchange" TechnicalProfileReferenceId="AADCommon-OpenIdConnect" />
					...
				</ClaimsExchanges>
			</OrchestrationStep>
			...
	</UserJourney>
</UserJourneys>
```
#### Update Deployment Scripts
11. Open `Xe/Infrastructure/B2C/azure-pipelines.yml`
12. Add three new parameters and set their values according to the new OpenIdConnect provider. These parameter names must be exactly the same as the ones in step 5. 
    - The `MetadataUrl `must be publicly accessible providing the OpenIdConnect description. 
    - Set the `IdentitProvider` to the unique name of the provider. Combination of the identity provider name and the username is used at the sign-in time to lookup the user's record in B2C active directory.
    - Set the `???????????office365_ClientSecretContainer` to B2C_1A_XeWebAppSecretKey. This identifies what certificate to be used for signing the exchanged messages between B2C and the OpenIdConnect Provider. Setting up the certificate container is handled by the deployment pipeline scripts. 
```yaml
param_office365_MetadataUrl: https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration
param_office365_ClientSecretContainer: B2C_1A_XeWebAppSecretKey
```
13. Commit the changes and run the deployment pipeline.