```rust
use axum::response::Response;
use axum::extract::State;
use axum::http::StatusCode;
use sqlx::{Sqlite, Transaction};
use local_cloud_axum::local::web::{AwsQueryBody, XmlResponse};
use local_cloud_db::LocalDb;
use crate::http::aws::iam::actions::action::Action;
use crate::http::aws::iam::actions::error::ApiError;
use crate::http::aws::iam::outputs::wrapper::OutputWrapper;
use crate::http::aws::iam::operations::ctx::OperationCtx;
use crate::http::aws::iam::operations::error::ActionError;
use aws_sdk_iam::operation::add_client_id_to_open_id_connect_provider::AddClientIdToOpenIdConnectProviderOutput;
use crate::http::aws::iam::types::add_client_id_to_open_id_connect_provider::AddClientIdToOpenIdConnectProviderRequest;
use aws_sdk_iam::operation::add_role_to_instance_profile::AddRoleToInstanceProfileOutput;
use crate::http::aws::iam::types::add_role_to_instance_profile::AddRoleToInstanceProfileRequest;
use aws_sdk_iam::operation::add_user_to_group::AddUserToGroupOutput;
use crate::http::aws::iam::types::add_user_to_group::AddUserToGroupRequest;
use aws_sdk_iam::operation::attach_group_policy::AttachGroupPolicyOutput;
use crate::http::aws::iam::types::attach_group_policy::AttachGroupPolicyRequest;
use aws_sdk_iam::operation::attach_role_policy::AttachRolePolicyOutput;
use crate::http::aws::iam::types::attach_role_policy::AttachRolePolicyRequest;
use aws_sdk_iam::operation::attach_user_policy::AttachUserPolicyOutput;
use crate::http::aws::iam::types::attach_user_policy::AttachUserPolicyRequest;
use aws_sdk_iam::operation::change_password::ChangePasswordOutput;
use crate::http::aws::iam::types::change_password::ChangePasswordRequest;
use aws_sdk_iam::operation::create_access_key::CreateAccessKeyOutput;
use crate::http::aws::iam::types::create_access_key::CreateAccessKeyRequest;
use aws_sdk_iam::operation::create_account_alias::CreateAccountAliasOutput;
use crate::http::aws::iam::types::create_account_alias::CreateAccountAliasRequest;
use aws_sdk_iam::operation::create_service_linked_role::CreateServiceLinkedRoleOutput;
use crate::http::aws::iam::types::create_service_linked_role::CreateServiceLinkedRoleRequest;
use aws_sdk_iam::operation::create_service_specific_credential::CreateServiceSpecificCredentialOutput;
use crate::http::aws::iam::types::create_service_specific_credential::CreateServiceSpecificCredentialRequest;
use aws_sdk_iam::operation::create_group::CreateGroupOutput;
use crate::http::aws::iam::types::create_group::CreateGroupRequest;
use aws_sdk_iam::operation::create_instance_profile::CreateInstanceProfileOutput;
use crate::http::aws::iam::types::create_instance_profile::CreateInstanceProfileRequest;
use aws_sdk_iam::operation::create_login_profile::CreateLoginProfileOutput;
use crate::http::aws::iam::types::create_login_profile::CreateLoginProfileRequest;
use aws_sdk_iam::operation::create_open_id_connect_provider::CreateOpenIdConnectProviderOutput;
use crate::http::aws::iam::types::create_open_id_connect_provider::CreateOpenIdConnectProviderRequest;
use aws_sdk_iam::operation::create_policy::CreatePolicyOutput;
use crate::http::aws::iam::types::create_policy::CreatePolicyRequest;
use aws_sdk_iam::operation::create_policy_version::CreatePolicyVersionOutput;
use crate::http::aws::iam::types::create_policy_version::CreatePolicyVersionRequest;
use aws_sdk_iam::operation::create_role::CreateRoleOutput;
use crate::http::aws::iam::types::create_role::CreateRoleRequest;
use aws_sdk_iam::operation::create_saml_provider::CreateSamlProviderOutput;
use crate::http::aws::iam::types::create_saml_provider::CreateSamlProviderRequest;
use aws_sdk_iam::operation::create_user::CreateUserOutput;
use crate::http::aws::iam::types::create_user::CreateUserRequest;
use aws_sdk_iam::operation::create_virtual_mfa_device::CreateVirtualMfaDeviceOutput;
use crate::http::aws::iam::types::create_virtual_mfa_device::CreateVirtualMfaDeviceRequest;
use aws_sdk_iam::operation::deactivate_mfa_device::DeactivateMfaDeviceOutput;
use crate::http::aws::iam::types::deactivate_mfa_device::DeactivateMfaDeviceRequest;
use aws_sdk_iam::operation::delete_access_key::DeleteAccessKeyOutput;
use crate::http::aws::iam::types::delete_access_key::DeleteAccessKeyRequest;
use aws_sdk_iam::operation::delete_account_alias::DeleteAccountAliasOutput;
use crate::http::aws::iam::types::delete_account_alias::DeleteAccountAliasRequest;
use aws_sdk_iam::operation::delete_account_password_policy::DeleteAccountPasswordPolicyOutput;
use crate::http::aws::iam::types::delete_account_password_policy::DeleteAccountPasswordPolicyRequest;
use aws_sdk_iam::operation::delete_group::DeleteGroupOutput;
use crate::http::aws::iam::types::delete_group::DeleteGroupRequest;
use aws_sdk_iam::operation::delete_group_policy::DeleteGroupPolicyOutput;
use crate::http::aws::iam::types::delete_group_policy::DeleteGroupPolicyRequest;
use aws_sdk_iam::operation::delete_instance_profile::DeleteInstanceProfileOutput;
use crate::http::aws::iam::types::delete_instance_profile::DeleteInstanceProfileRequest;
use aws_sdk_iam::operation::delete_login_profile::DeleteLoginProfileOutput;
use crate::http::aws::iam::types::delete_login_profile::DeleteLoginProfileRequest;
use aws_sdk_iam::operation::delete_open_id_connect_provider::DeleteOpenIdConnectProviderOutput;
use crate::http::aws::iam::types::delete_open_id_connect_provider::DeleteOpenIdConnectProviderRequest;
use aws_sdk_iam::operation::delete_policy::DeletePolicyOutput;
use crate::http::aws::iam::types::delete_policy::DeletePolicyRequest;
use aws_sdk_iam::operation::delete_policy_version::DeletePolicyVersionOutput;
use crate::http::aws::iam::types::delete_policy_version::DeletePolicyVersionRequest;
use aws_sdk_iam::operation::delete_role::DeleteRoleOutput;
use crate::http::aws::iam::types::delete_role::DeleteRoleRequest;
use aws_sdk_iam::operation::delete_role_permissions_boundary::DeleteRolePermissionsBoundaryOutput;
use crate::http::aws::iam::types::delete_role_permissions_boundary::DeleteRolePermissionsBoundaryRequest;
use aws_sdk_iam::operation::delete_role_policy::DeleteRolePolicyOutput;
use crate::http::aws::iam::types::delete_role_policy::DeleteRolePolicyRequest;
use aws_sdk_iam::operation::delete_saml_provider::DeleteSamlProviderOutput;
use crate::http::aws::iam::types::delete_saml_provider::DeleteSamlProviderRequest;
use aws_sdk_iam::operation::delete_server_certificate::DeleteServerCertificateOutput;
use crate::http::aws::iam::types::delete_server_certificate::DeleteServerCertificateRequest;
use aws_sdk_iam::operation::delete_service_linked_role::DeleteServiceLinkedRoleOutput;
use crate::http::aws::iam::types::delete_service_linked_role::DeleteServiceLinkedRoleRequest;
use aws_sdk_iam::operation::delete_service_specific_credential::DeleteServiceSpecificCredentialOutput;
use crate::http::aws::iam::types::delete_service_specific_credential::DeleteServiceSpecificCredentialRequest;
use aws_sdk_iam::operation::delete_signing_certificate::DeleteSigningCertificateOutput;
use crate::http::aws::iam::types::delete_signing_certificate::DeleteSigningCertificateRequest;
use aws_sdk_iam::operation::delete_ssh_public_key::DeleteSshPublicKeyOutput;
use crate::http::aws::iam::types::delete_ssh_public_key::DeleteSshPublicKeyRequest;
use aws_sdk_iam::operation::delete_user::DeleteUserOutput;
use crate::http::aws::iam::types::delete_user::DeleteUserRequest;
use aws_sdk_iam::operation::delete_user_permissions_boundary::DeleteUserPermissionsBoundaryOutput;
use crate::http::aws::iam::types::delete_user_permissions_boundary::DeleteUserPermissionsBoundaryRequest;
use aws_sdk_iam::operation::delete_user_policy::DeleteUserPolicyOutput;
use crate::http::aws::iam::types::delete_user_policy::DeleteUserPolicyRequest;
use aws_sdk_iam::operation::delete_virtual_mfa_device::DeleteVirtualMfaDeviceOutput;
use crate::http::aws::iam::types::delete_virtual_mfa_device::DeleteVirtualMfaDeviceRequest;
use aws_sdk_iam::operation::detach_group_policy::DetachGroupPolicyOutput;
use crate::http::aws::iam::types::detach_group_policy::DetachGroupPolicyRequest;
use aws_sdk_iam::operation::detach_role_policy::DetachRolePolicyOutput;
use crate::http::aws::iam::types::detach_role_policy::DetachRolePolicyRequest;
use aws_sdk_iam::operation::detach_user_policy::DetachUserPolicyOutput;
use crate::http::aws::iam::types::detach_user_policy::DetachUserPolicyRequest;
use aws_sdk_iam::operation::enable_mfa_device::EnableMfaDeviceOutput;
use crate::http::aws::iam::types::enable_mfa_device::EnableMfaDeviceRequest;
use aws_sdk_iam::operation::generate_credential_report::GenerateCredentialReportOutput;
use crate::http::aws::iam::types::generate_credential_report::GenerateCredentialReportRequest;
use aws_sdk_iam::operation::generate_organizations_access_report::GenerateOrganizationsAccessReportOutput;
use crate::http::aws::iam::types::generate_organizations_access_report::GenerateOrganizationsAccessReportRequest;
use aws_sdk_iam::operation::generate_service_last_accessed_details::GenerateServiceLastAccessedDetailsOutput;
use crate::http::aws::iam::types::generate_service_last_accessed_details::GenerateServiceLastAccessedDetailsRequest;
use aws_sdk_iam::operation::get_access_key_last_used::GetAccessKeyLastUsedOutput;
use crate::http::aws::iam::types::get_access_key_last_used::GetAccessKeyLastUsedRequest;
use aws_sdk_iam::operation::get_account_authorization_details::GetAccountAuthorizationDetailsOutput;
use crate::http::aws::iam::types::get_account_authorization_details::GetAccountAuthorizationDetailsRequest;
use aws_sdk_iam::operation::get_account_password_policy::GetAccountPasswordPolicyOutput;
use crate::http::aws::iam::types::get_account_password_policy::GetAccountPasswordPolicyRequest;
use aws_sdk_iam::operation::get_account_summary::GetAccountSummaryOutput;
use crate::http::aws::iam::types::get_account_summary::GetAccountSummaryRequest;
use aws_sdk_iam::operation::get_context_keys_for_custom_policy::GetContextKeysForCustomPolicyOutput;
use crate::http::aws::iam::types::get_context_keys_for_custom_policy::GetContextKeysForCustomPolicyRequest;
use aws_sdk_iam::operation::get_context_keys_for_principal_policy::GetContextKeysForPrincipalPolicyOutput;
use crate::http::aws::iam::types::get_context_keys_for_principal_policy::GetContextKeysForPrincipalPolicyRequest;
use aws_sdk_iam::operation::get_credential_report::GetCredentialReportOutput;
use crate::http::aws::iam::types::get_credential_report::GetCredentialReportRequest;
use aws_sdk_iam::operation::get_group::GetGroupOutput;
use crate::http::aws::iam::types::get_group::GetGroupRequest;
use aws_sdk_iam::operation::get_group_policy::GetGroupPolicyOutput;
use crate::http::aws::iam::types::get_group_policy::GetGroupPolicyRequest;
use aws_sdk_iam::operation::get_instance_profile::GetInstanceProfileOutput;
use crate::http::aws::iam::types::get_instance_profile::GetInstanceProfileRequest;
use aws_sdk_iam::operation::get_login_profile::GetLoginProfileOutput;
use crate::http::aws::iam::types::get_login_profile::GetLoginProfileRequest;
use aws_sdk_iam::operation::get_mfa_device::GetMfaDeviceOutput;
use crate::http::aws::iam::types::get_mfa_device::GetMfaDeviceRequest;
use aws_sdk_iam::operation::get_open_id_connect_provider::GetOpenIdConnectProviderOutput;
use crate::http::aws::iam::types::get_open_id_connect_provider::GetOpenIdConnectProviderRequest;
use aws_sdk_iam::operation::get_organizations_access_report::GetOrganizationsAccessReportOutput;
use crate::http::aws::iam::types::get_organizations_access_report::GetOrganizationsAccessReportRequest;
use aws_sdk_iam::operation::get_policy::GetPolicyOutput;
use crate::http::aws::iam::types::get_policy::GetPolicyRequest;
use aws_sdk_iam::operation::get_policy_version::GetPolicyVersionOutput;
use crate::http::aws::iam::types::get_policy_version::GetPolicyVersionRequest;
use aws_sdk_iam::operation::get_role::GetRoleOutput;
use crate::http::aws::iam::types::get_role::GetRoleRequest;
use aws_sdk_iam::operation::get_role_policy::GetRolePolicyOutput;
use crate::http::aws::iam::types::get_role_policy::GetRolePolicyRequest;
use aws_sdk_iam::operation::get_saml_provider::GetSamlProviderOutput;
use crate::http::aws::iam::types::get_saml_provider::GetSamlProviderRequest;
use aws_sdk_iam::operation::get_server_certificate::GetServerCertificateOutput;
use crate::http::aws::iam::types::get_server_certificate::GetServerCertificateRequest;
use aws_sdk_iam::operation::get_service_last_accessed_details::GetServiceLastAccessedDetailsOutput;
use crate::http::aws::iam::types::get_service_last_accessed_details::GetServiceLastAccessedDetailsRequest;
use aws_sdk_iam::operation::get_service_last_accessed_details_with_entities::GetServiceLastAccessedDetailsWithEntitiesOutput;
use crate::http::aws::iam::types::get_service_last_accessed_details_with_entities::GetServiceLastAccessedDetailsWithEntitiesRequest;
use aws_sdk_iam::operation::get_service_linked_role_deletion_status::GetServiceLinkedRoleDeletionStatusOutput;
use crate::http::aws::iam::types::get_service_linked_role_deletion_status::GetServiceLinkedRoleDeletionStatusRequest;
use aws_sdk_iam::operation::get_ssh_public_key::GetSshPublicKeyOutput;
use crate::http::aws::iam::types::get_ssh_public_key::GetSshPublicKeyRequest;
use aws_sdk_iam::operation::get_user::GetUserOutput;
use crate::http::aws::iam::types::get_user::GetUserRequest;
use aws_sdk_iam::operation::get_user_policy::GetUserPolicyOutput;
use crate::http::aws::iam::types::get_user_policy::GetUserPolicyRequest;
use aws_sdk_iam::operation::list_access_keys::ListAccessKeysOutput;
use crate::http::aws::iam::types::list_access_keys::ListAccessKeysRequest;
use aws_sdk_iam::operation::list_account_aliases::ListAccountAliasesOutput;
use crate::http::aws::iam::types::list_account_aliases::ListAccountAliasesRequest;
use aws_sdk_iam::operation::list_attached_group_policies::ListAttachedGroupPoliciesOutput;
use crate::http::aws::iam::types::list_attached_group_policies::ListAttachedGroupPoliciesRequest;
use aws_sdk_iam::operation::list_attached_role_policies::ListAttachedRolePoliciesOutput;
use crate::http::aws::iam::types::list_attached_role_policies::ListAttachedRolePoliciesRequest;
use aws_sdk_iam::operation::list_attached_user_policies::ListAttachedUserPoliciesOutput;
use crate::http::aws::iam::types::list_attached_user_policies::ListAttachedUserPoliciesRequest;
use aws_sdk_iam::operation::list_entities_for_policy::ListEntitiesForPolicyOutput;
use crate::http::aws::iam::types::list_entities_for_policy::ListEntitiesForPolicyRequest;
use aws_sdk_iam::operation::list_group_policies::ListGroupPoliciesOutput;
use crate::http::aws::iam::types::list_group_policies::ListGroupPoliciesRequest;
use aws_sdk_iam::operation::list_groups::ListGroupsOutput;
use crate::http::aws::iam::types::list_groups::ListGroupsRequest;
use aws_sdk_iam::operation::list_groups_for_user::ListGroupsForUserOutput;
use crate::http::aws::iam::types::list_groups_for_user::ListGroupsForUserRequest;
use aws_sdk_iam::operation::list_instance_profile_tags::ListInstanceProfileTagsOutput;
use crate::http::aws::iam::types::list_instance_profile_tags::ListInstanceProfileTagsRequest;
use aws_sdk_iam::operation::list_instance_profiles::ListInstanceProfilesOutput;
use crate::http::aws::iam::types::list_instance_profiles::ListInstanceProfilesRequest;
use aws_sdk_iam::operation::list_instance_profiles_for_role::ListInstanceProfilesForRoleOutput;
use crate::http::aws::iam::types::list_instance_profiles_for_role::ListInstanceProfilesForRoleRequest;
use aws_sdk_iam::operation::list_mfa_device_tags::ListMfaDeviceTagsOutput;
use crate::http::aws::iam::types::list_mfa_device_tags::ListMfaDeviceTagsRequest;
use aws_sdk_iam::operation::list_mfa_devices::ListMfaDevicesOutput;
use crate::http::aws::iam::types::list_mfa_devices::ListMfaDevicesRequest;
use aws_sdk_iam::operation::list_open_id_connect_provider_tags::ListOpenIdConnectProviderTagsOutput;
use crate::http::aws::iam::types::list_open_id_connect_provider_tags::ListOpenIdConnectProviderTagsRequest;
use aws_sdk_iam::operation::list_open_id_connect_providers::ListOpenIdConnectProvidersOutput;
use crate::http::aws::iam::types::list_open_id_connect_providers::ListOpenIdConnectProvidersRequest;
use aws_sdk_iam::operation::list_policies::ListPoliciesOutput;
use crate::http::aws::iam::types::list_policies::ListPoliciesRequest;
use aws_sdk_iam::operation::list_policies_granting_service_access::ListPoliciesGrantingServiceAccessOutput;
use crate::http::aws::iam::types::list_policies_granting_service_access::ListPoliciesGrantingServiceAccessRequest;
use aws_sdk_iam::operation::list_policy_tags::ListPolicyTagsOutput;
use crate::http::aws::iam::types::list_policy_tags::ListPolicyTagsRequest;
use aws_sdk_iam::operation::list_policy_versions::ListPolicyVersionsOutput;
use crate::http::aws::iam::types::list_policy_versions::ListPolicyVersionsRequest;
use aws_sdk_iam::operation::list_role_policies::ListRolePoliciesOutput;
use crate::http::aws::iam::types::list_role_policies::ListRolePoliciesRequest;
use aws_sdk_iam::operation::list_role_tags::ListRoleTagsOutput;
use crate::http::aws::iam::types::list_role_tags::ListRoleTagsRequest;
use aws_sdk_iam::operation::list_roles::ListRolesOutput;
use crate::http::aws::iam::types::list_roles::ListRolesRequest;
use aws_sdk_iam::operation::list_saml_provider_tags::ListSamlProviderTagsOutput;
use crate::http::aws::iam::types::list_saml_provider_tags::ListSamlProviderTagsRequest;
use aws_sdk_iam::operation::list_saml_providers::ListSamlProvidersOutput;
use crate::http::aws::iam::types::list_saml_providers::ListSamlProvidersRequest;
use aws_sdk_iam::operation::list_server_certificate_tags::ListServerCertificateTagsOutput;
use crate::http::aws::iam::types::list_server_certificate_tags::ListServerCertificateTagsRequest;
use aws_sdk_iam::operation::list_server_certificates::ListServerCertificatesOutput;
use crate::http::aws::iam::types::list_server_certificates::ListServerCertificatesRequest;
use aws_sdk_iam::operation::list_service_specific_credentials::ListServiceSpecificCredentialsOutput;
use crate::http::aws::iam::types::list_service_specific_credentials::ListServiceSpecificCredentialsRequest;
use aws_sdk_iam::operation::list_signing_certificates::ListSigningCertificatesOutput;
use crate::http::aws::iam::types::list_signing_certificates::ListSigningCertificatesRequest;
use aws_sdk_iam::operation::list_ssh_public_keys::ListSshPublicKeysOutput;
use crate::http::aws::iam::types::list_ssh_public_keys::ListSshPublicKeysRequest;
use aws_sdk_iam::operation::list_user_policies::ListUserPoliciesOutput;
use crate::http::aws::iam::types::list_user_policies::ListUserPoliciesRequest;
use aws_sdk_iam::operation::list_user_tags::ListUserTagsOutput;
use crate::http::aws::iam::types::list_user_tags::ListUserTagsRequest;
use aws_sdk_iam::operation::list_users::ListUsersOutput;
use crate::http::aws::iam::types::list_users::ListUsersRequest;
use aws_sdk_iam::operation::list_virtual_mfa_devices::ListVirtualMfaDevicesOutput;
use crate::http::aws::iam::types::list_virtual_mfa_devices::ListVirtualMfaDevicesRequest;
use aws_sdk_iam::operation::put_group_policy::PutGroupPolicyOutput;
use crate::http::aws::iam::types::put_group_policy::PutGroupPolicyRequest;
use aws_sdk_iam::operation::put_role_permissions_boundary::PutRolePermissionsBoundaryOutput;
use crate::http::aws::iam::types::put_role_permissions_boundary::PutRolePermissionsBoundaryRequest;
use aws_sdk_iam::operation::put_role_policy::PutRolePolicyOutput;
use crate::http::aws::iam::types::put_role_policy::PutRolePolicyRequest;
use aws_sdk_iam::operation::put_user_permissions_boundary::PutUserPermissionsBoundaryOutput;
use crate::http::aws::iam::types::put_user_permissions_boundary::PutUserPermissionsBoundaryRequest;
use aws_sdk_iam::operation::put_user_policy::PutUserPolicyOutput;
use crate::http::aws::iam::types::put_user_policy::PutUserPolicyRequest;
use aws_sdk_iam::operation::remove_client_id_from_open_id_connect_provider::RemoveClientIdFromOpenIdConnectProviderOutput;
use crate::http::aws::iam::types::remove_client_id_from_open_id_connect_provider::RemoveClientIdFromOpenIdConnectProviderRequest;
use aws_sdk_iam::operation::remove_role_from_instance_profile::RemoveRoleFromInstanceProfileOutput;
use crate::http::aws::iam::types::remove_role_from_instance_profile::RemoveRoleFromInstanceProfileRequest;
use aws_sdk_iam::operation::remove_user_from_group::RemoveUserFromGroupOutput;
use crate::http::aws::iam::types::remove_user_from_group::RemoveUserFromGroupRequest;
use aws_sdk_iam::operation::reset_service_specific_credential::ResetServiceSpecificCredentialOutput;
use crate::http::aws::iam::types::reset_service_specific_credential::ResetServiceSpecificCredentialRequest;
use aws_sdk_iam::operation::resync_mfa_device::ResyncMfaDeviceOutput;
use crate::http::aws::iam::types::resync_mfa_device::ResyncMfaDeviceRequest;
use aws_sdk_iam::operation::set_default_policy_version::SetDefaultPolicyVersionOutput;
use crate::http::aws::iam::types::set_default_policy_version::SetDefaultPolicyVersionRequest;
use aws_sdk_iam::operation::set_security_token_service_preferences::SetSecurityTokenServicePreferencesOutput;
use crate::http::aws::iam::types::set_security_token_service_preferences::SetSecurityTokenServicePreferencesRequest;
use aws_sdk_iam::operation::simulate_custom_policy::SimulateCustomPolicyOutput;
use crate::http::aws::iam::types::simulate_custom_policy::SimulateCustomPolicyRequest;
use aws_sdk_iam::operation::simulate_principal_policy::SimulatePrincipalPolicyOutput;
use crate::http::aws::iam::types::simulate_principal_policy::SimulatePrincipalPolicyRequest;
use aws_sdk_iam::operation::tag_instance_profile::TagInstanceProfileOutput;
use crate::http::aws::iam::types::tag_instance_profile::TagInstanceProfileRequest;
use aws_sdk_iam::operation::tag_mfa_device::TagMfaDeviceOutput;
use crate::http::aws::iam::types::tag_mfa_device::TagMfaDeviceRequest;
use aws_sdk_iam::operation::tag_open_id_connect_provider::TagOpenIdConnectProviderOutput;
use crate::http::aws::iam::types::tag_open_id_connect_provider::TagOpenIdConnectProviderRequest;
use aws_sdk_iam::operation::tag_policy::TagPolicyOutput;
use crate::http::aws::iam::types::tag_policy::TagPolicyRequest;
use aws_sdk_iam::operation::tag_role::TagRoleOutput;
use crate::http::aws::iam::types::tag_role::TagRoleRequest;
use aws_sdk_iam::operation::tag_saml_provider::TagSamlProviderOutput;
use crate::http::aws::iam::types::tag_saml_provider::TagSamlProviderRequest;
use aws_sdk_iam::operation::tag_server_certificate::TagServerCertificateOutput;
use crate::http::aws::iam::types::tag_server_certificate::TagServerCertificateRequest;
use aws_sdk_iam::operation::tag_user::TagUserOutput;
use crate::http::aws::iam::types::tag_user::TagUserRequest;
use aws_sdk_iam::operation::untag_instance_profile::UntagInstanceProfileOutput;
use crate::http::aws::iam::types::untag_instance_profile::UntagInstanceProfileRequest;
use aws_sdk_iam::operation::untag_mfa_device::UntagMfaDeviceOutput;
use crate::http::aws::iam::types::untag_mfa_device::UntagMfaDeviceRequest;
use aws_sdk_iam::operation::untag_open_id_connect_provider::UntagOpenIdConnectProviderOutput;
use crate::http::aws::iam::types::untag_open_id_connect_provider::UntagOpenIdConnectProviderRequest;
use aws_sdk_iam::operation::untag_policy::UntagPolicyOutput;
use crate::http::aws::iam::types::untag_policy::UntagPolicyRequest;
use aws_sdk_iam::operation::untag_role::UntagRoleOutput;
use crate::http::aws::iam::types::untag_role::UntagRoleRequest;
use aws_sdk_iam::operation::untag_saml_provider::UntagSamlProviderOutput;
use crate::http::aws::iam::types::untag_saml_provider::UntagSamlProviderRequest;
use aws_sdk_iam::operation::untag_server_certificate::UntagServerCertificateOutput;
use crate::http::aws::iam::types::untag_server_certificate::UntagServerCertificateRequest;
use aws_sdk_iam::operation::untag_user::UntagUserOutput;
use crate::http::aws::iam::types::untag_user::UntagUserRequest;
use aws_sdk_iam::operation::update_access_key::UpdateAccessKeyOutput;
use crate::http::aws::iam::types::update_access_key::UpdateAccessKeyRequest;
use aws_sdk_iam::operation::update_account_password_policy::UpdateAccountPasswordPolicyOutput;
use crate::http::aws::iam::types::update_account_password_policy::UpdateAccountPasswordPolicyRequest;
use aws_sdk_iam::operation::update_assume_role_policy::UpdateAssumeRolePolicyOutput;
use crate::http::aws::iam::types::update_assume_role_policy::UpdateAssumeRolePolicyRequest;
use aws_sdk_iam::operation::update_group::UpdateGroupOutput;
use crate::http::aws::iam::types::update_group::UpdateGroupRequest;
use aws_sdk_iam::operation::update_login_profile::UpdateLoginProfileOutput;
use crate::http::aws::iam::types::update_login_profile::UpdateLoginProfileRequest;
use aws_sdk_iam::operation::update_open_id_connect_provider_thumbprint::UpdateOpenIdConnectProviderThumbprintOutput;
use crate::http::aws::iam::types::update_open_id_connect_provider_thumbprint::UpdateOpenIdConnectProviderThumbprintRequest;
use aws_sdk_iam::operation::update_role::UpdateRoleOutput;
use crate::http::aws::iam::types::update_role::UpdateRoleRequest;
use aws_sdk_iam::operation::update_role_description::UpdateRoleDescriptionOutput;
use crate::http::aws::iam::types::update_role_description::UpdateRoleDescriptionRequest;
use aws_sdk_iam::operation::update_saml_provider::UpdateSamlProviderOutput;
use crate::http::aws::iam::types::update_saml_provider::UpdateSamlProviderRequest;
use aws_sdk_iam::operation::update_server_certificate::UpdateServerCertificateOutput;
use crate::http::aws::iam::types::update_server_certificate::UpdateServerCertificateRequest;
use aws_sdk_iam::operation::update_service_specific_credential::UpdateServiceSpecificCredentialOutput;
use crate::http::aws::iam::types::update_service_specific_credential::UpdateServiceSpecificCredentialRequest;
use aws_sdk_iam::operation::update_signing_certificate::UpdateSigningCertificateOutput;
use crate::http::aws::iam::types::update_signing_certificate::UpdateSigningCertificateRequest;
use aws_sdk_iam::operation::update_ssh_public_key::UpdateSshPublicKeyOutput;
use crate::http::aws::iam::types::update_ssh_public_key::UpdateSshPublicKeyRequest;
use aws_sdk_iam::operation::update_user::UpdateUserOutput;
use crate::http::aws::iam::types::update_user::UpdateUserRequest;
use aws_sdk_iam::operation::upload_server_certificate::UploadServerCertificateOutput;
use crate::http::aws::iam::types::upload_server_certificate::UploadServerCertificateRequest;
use aws_sdk_iam::operation::upload_signing_certificate::UploadSigningCertificateOutput;
use crate::http::aws::iam::types::upload_signing_certificate::UploadSigningCertificateRequest;
use aws_sdk_iam::operation::upload_ssh_public_key::UploadSshPublicKeyOutput;
use crate::http::aws::iam::types::upload_ssh_public_key::UploadSshPublicKeyRequest;
#[derive(serde::Deserialize, Debug)]
#[serde(tag = "Action")]
#[non_exhaustive]
pub(crate) enum AwsRequest {
    AddClientIDToOpenIDConnectProvider(AddClientIdToOpenIdConnectProviderRequest),
    AddRoleToInstanceProfile(AddRoleToInstanceProfileRequest),
    AddUserToGroup(AddUserToGroupRequest),
    AttachGroupPolicy(AttachGroupPolicyRequest),
    AttachRolePolicy(AttachRolePolicyRequest),
    AttachUserPolicy(AttachUserPolicyRequest),
    ChangePassword(ChangePasswordRequest),
    CreateAccessKey(CreateAccessKeyRequest),
    CreateAccountAlias(CreateAccountAliasRequest),
    CreateServiceLinkedRole(CreateServiceLinkedRoleRequest),
    CreateServiceSpecificCredential(CreateServiceSpecificCredentialRequest),
    CreateGroup(CreateGroupRequest),
    CreateInstanceProfile(CreateInstanceProfileRequest),
    CreateLoginProfile(CreateLoginProfileRequest),
    CreateOpenIDConnectProvider(CreateOpenIdConnectProviderRequest),
    CreatePolicy(CreatePolicyRequest),
    CreatePolicyVersion(CreatePolicyVersionRequest),
    CreateRole(CreateRoleRequest),
    CreateSAMLProvider(CreateSamlProviderRequest),
    CreateUser(CreateUserRequest),
    CreateVirtualMFADevice(CreateVirtualMfaDeviceRequest),
    DeactivateMFADevice(DeactivateMfaDeviceRequest),
    DeleteAccessKey(DeleteAccessKeyRequest),
    DeleteAccountAlias(DeleteAccountAliasRequest),
    DeleteAccountPasswordPolicy(DeleteAccountPasswordPolicyRequest),
    DeleteGroup(DeleteGroupRequest),
    DeleteGroupPolicy(DeleteGroupPolicyRequest),
    DeleteInstanceProfile(DeleteInstanceProfileRequest),
    DeleteLoginProfile(DeleteLoginProfileRequest),
    DeleteOpenIDConnectProvider(DeleteOpenIdConnectProviderRequest),
    DeletePolicy(DeletePolicyRequest),
    DeletePolicyVersion(DeletePolicyVersionRequest),
    DeleteRole(DeleteRoleRequest),
    DeleteRolePermissionsBoundary(DeleteRolePermissionsBoundaryRequest),
    DeleteRolePolicy(DeleteRolePolicyRequest),
    DeleteSAMLProvider(DeleteSamlProviderRequest),
    DeleteServerCertificate(DeleteServerCertificateRequest),
    DeleteServiceLinkedRole(DeleteServiceLinkedRoleRequest),
    DeleteServiceSpecificCredential(DeleteServiceSpecificCredentialRequest),
    DeleteSigningCertificate(DeleteSigningCertificateRequest),
    DeleteSSHPublicKey(DeleteSshPublicKeyRequest),
    DeleteUser(DeleteUserRequest),
    DeleteUserPermissionsBoundary(DeleteUserPermissionsBoundaryRequest),
    DeleteUserPolicy(DeleteUserPolicyRequest),
    DeleteVirtualMFADevice(DeleteVirtualMfaDeviceRequest),
    DetachGroupPolicy(DetachGroupPolicyRequest),
    DetachRolePolicy(DetachRolePolicyRequest),
    DetachUserPolicy(DetachUserPolicyRequest),
    EnableMFADevice(EnableMfaDeviceRequest),
    GenerateCredentialReport(GenerateCredentialReportRequest),
    GenerateOrganizationsAccessReport(GenerateOrganizationsAccessReportRequest),
    GenerateServiceLastAccessedDetails(GenerateServiceLastAccessedDetailsRequest),
    GetAccessKeyLastUsed(GetAccessKeyLastUsedRequest),
    GetAccountAuthorizationDetails(GetAccountAuthorizationDetailsRequest),
    GetAccountPasswordPolicy(GetAccountPasswordPolicyRequest),
    GetAccountSummary(GetAccountSummaryRequest),
    GetContextKeysForCustomPolicy(GetContextKeysForCustomPolicyRequest),
    GetContextKeysForPrincipalPolicy(GetContextKeysForPrincipalPolicyRequest),
    GetCredentialReport(GetCredentialReportRequest),
    GetGroup(GetGroupRequest),
    GetGroupPolicy(GetGroupPolicyRequest),
    GetInstanceProfile(GetInstanceProfileRequest),
    GetLoginProfile(GetLoginProfileRequest),
    GetMFADevice(GetMfaDeviceRequest),
    GetOpenIDConnectProvider(GetOpenIdConnectProviderRequest),
    GetOrganizationsAccessReport(GetOrganizationsAccessReportRequest),
    GetPolicy(GetPolicyRequest),
    GetPolicyVersion(GetPolicyVersionRequest),
    GetRole(GetRoleRequest),
    GetRolePolicy(GetRolePolicyRequest),
    GetSAMLProvider(GetSamlProviderRequest),
    GetServerCertificate(GetServerCertificateRequest),
    GetServiceLastAccessedDetails(GetServiceLastAccessedDetailsRequest),
    GetServiceLastAccessedDetailsWithEntities(GetServiceLastAccessedDetailsWithEntitiesRequest),
    GetServiceLinkedRoleDeletionStatus(GetServiceLinkedRoleDeletionStatusRequest),
    GetSSHPublicKey(GetSshPublicKeyRequest),
    GetUser(GetUserRequest),
    GetUserPolicy(GetUserPolicyRequest),
    ListAccessKeys(ListAccessKeysRequest),
    ListAccountAliases(ListAccountAliasesRequest),
    ListAttachedGroupPolicies(ListAttachedGroupPoliciesRequest),
    ListAttachedRolePolicies(ListAttachedRolePoliciesRequest),
    ListAttachedUserPolicies(ListAttachedUserPoliciesRequest),
    ListEntitiesForPolicy(ListEntitiesForPolicyRequest),
    ListGroupPolicies(ListGroupPoliciesRequest),
    ListGroups(ListGroupsRequest),
    ListGroupsForUser(ListGroupsForUserRequest),
    ListInstanceProfileTags(ListInstanceProfileTagsRequest),
    ListInstanceProfiles(ListInstanceProfilesRequest),
    ListInstanceProfilesForRole(ListInstanceProfilesForRoleRequest),
    ListMFADeviceTags(ListMfaDeviceTagsRequest),
    ListMFADevices(ListMfaDevicesRequest),
    ListOpenIDConnectProviderTags(ListOpenIdConnectProviderTagsRequest),
    ListOpenIDConnectProviders(ListOpenIdConnectProvidersRequest),
    ListPolicies(ListPoliciesRequest),
    ListPoliciesGrantingServiceAccess(ListPoliciesGrantingServiceAccessRequest),
    ListPolicyTags(ListPolicyTagsRequest),
    ListPolicyVersions(ListPolicyVersionsRequest),
    ListRolePolicies(ListRolePoliciesRequest),
    ListRoleTags(ListRoleTagsRequest),
    ListRoles(ListRolesRequest),
    ListSAMLProviderTags(ListSamlProviderTagsRequest),
    ListSAMLProviders(ListSamlProvidersRequest),
    ListServerCertificateTags(ListServerCertificateTagsRequest),
    ListServerCertificates(ListServerCertificatesRequest),
    ListServiceSpecificCredentials(ListServiceSpecificCredentialsRequest),
    ListSigningCertificates(ListSigningCertificatesRequest),
    ListSSHPublicKeys(ListSshPublicKeysRequest),
    ListUserPolicies(ListUserPoliciesRequest),
    ListUserTags(ListUserTagsRequest),
    ListUsers(ListUsersRequest),
    ListVirtualMFADevices(ListVirtualMfaDevicesRequest),
    PutGroupPolicy(PutGroupPolicyRequest),
    PutRolePermissionsBoundary(PutRolePermissionsBoundaryRequest),
    PutRolePolicy(PutRolePolicyRequest),
    PutUserPermissionsBoundary(PutUserPermissionsBoundaryRequest),
    PutUserPolicy(PutUserPolicyRequest),
    RemoveClientIDFromOpenIDConnectProvider(RemoveClientIdFromOpenIdConnectProviderRequest),
    RemoveRoleFromInstanceProfile(RemoveRoleFromInstanceProfileRequest),
    RemoveUserFromGroup(RemoveUserFromGroupRequest),
    ResetServiceSpecificCredential(ResetServiceSpecificCredentialRequest),
    ResyncMFADevice(ResyncMfaDeviceRequest),
    SetDefaultPolicyVersion(SetDefaultPolicyVersionRequest),
    SetSecurityTokenServicePreferences(SetSecurityTokenServicePreferencesRequest),
    SimulateCustomPolicy(SimulateCustomPolicyRequest),
    SimulatePrincipalPolicy(SimulatePrincipalPolicyRequest),
    TagInstanceProfile(TagInstanceProfileRequest),
    TagMFADevice(TagMfaDeviceRequest),
    TagOpenIDConnectProvider(TagOpenIdConnectProviderRequest),
    TagPolicy(TagPolicyRequest),
    TagRole(TagRoleRequest),
    TagSAMLProvider(TagSamlProviderRequest),
    TagServerCertificate(TagServerCertificateRequest),
    TagUser(TagUserRequest),
    UntagInstanceProfile(UntagInstanceProfileRequest),
    UntagMFADevice(UntagMfaDeviceRequest),
    UntagOpenIDConnectProvider(UntagOpenIdConnectProviderRequest),
    UntagPolicy(UntagPolicyRequest),
    UntagRole(UntagRoleRequest),
    UntagSAMLProvider(UntagSamlProviderRequest),
    UntagServerCertificate(UntagServerCertificateRequest),
    UntagUser(UntagUserRequest),
    UpdateAccessKey(UpdateAccessKeyRequest),
    UpdateAccountPasswordPolicy(UpdateAccountPasswordPolicyRequest),
    UpdateAssumeRolePolicy(UpdateAssumeRolePolicyRequest),
    UpdateGroup(UpdateGroupRequest),
    UpdateLoginProfile(UpdateLoginProfileRequest),
    UpdateOpenIDConnectProviderThumbprint(UpdateOpenIdConnectProviderThumbprintRequest),
    UpdateRole(UpdateRoleRequest),
    UpdateRoleDescription(UpdateRoleDescriptionRequest),
    UpdateSAMLProvider(UpdateSamlProviderRequest),
    UpdateServerCertificate(UpdateServerCertificateRequest),
    UpdateServiceSpecificCredential(UpdateServiceSpecificCredentialRequest),
    UpdateSigningCertificate(UpdateSigningCertificateRequest),
    UpdateSSHPublicKey(UpdateSshPublicKeyRequest),
    UpdateUser(UpdateUserRequest),
    UploadServerCertificate(UploadServerCertificateRequest),
    UploadSigningCertificate(UploadSigningCertificateRequest),
    UploadSSHPublicKey(UploadSshPublicKeyRequest),
}
const CONTENT_TYPE_HEADER: &str = "Content-Type";
const CONTENT_TYPE_HEADER_VALUE: &str = "text/xml; charset=utf-8";
pub(crate) async fn handle(State(db): State<LocalDb>, ctx: OperationCtx, aws_query: AwsQueryBody<AwsRequest>) -> Response<String> {
    let aws_request = aws_query.into_inner();

    let output: Result<XmlResponse, ActionError> = match aws_request {
        AwsRequest::AddClientIDToOpenIDConnectProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::AddRoleToInstanceProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::AddUserToGroup(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::AttachGroupPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::AttachRolePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::AttachUserPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ChangePassword(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateAccessKey(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateAccountAlias(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateServiceLinkedRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateServiceSpecificCredential(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateGroup(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateInstanceProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateLoginProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateOpenIDConnectProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreatePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreatePolicyVersion(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateSAMLProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateUser(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::CreateVirtualMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeactivateMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteAccessKey(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteAccountAlias(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteAccountPasswordPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteGroup(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteGroupPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteInstanceProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteLoginProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteOpenIDConnectProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeletePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeletePolicyVersion(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteRolePermissionsBoundary(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteRolePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteSAMLProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteServerCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteServiceLinkedRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteServiceSpecificCredential(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteSigningCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteSSHPublicKey(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteUser(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteUserPermissionsBoundary(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteUserPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DeleteVirtualMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DetachGroupPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DetachRolePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::DetachUserPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::EnableMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GenerateCredentialReport(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GenerateOrganizationsAccessReport(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GenerateServiceLastAccessedDetails(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetAccessKeyLastUsed(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetAccountAuthorizationDetails(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetAccountPasswordPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetAccountSummary(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetContextKeysForCustomPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetContextKeysForPrincipalPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetCredentialReport(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetGroup(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetGroupPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetInstanceProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetLoginProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetOpenIDConnectProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetOrganizationsAccessReport(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetPolicyVersion(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetRolePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetSAMLProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetServerCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetServiceLastAccessedDetails(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetServiceLastAccessedDetailsWithEntities(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetServiceLinkedRoleDeletionStatus(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetSSHPublicKey(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetUser(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::GetUserPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListAccessKeys(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListAccountAliases(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListAttachedGroupPolicies(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListAttachedRolePolicies(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListAttachedUserPolicies(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListEntitiesForPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListGroupPolicies(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListGroups(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListGroupsForUser(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListInstanceProfileTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListInstanceProfiles(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListInstanceProfilesForRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListMFADeviceTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListMFADevices(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListOpenIDConnectProviderTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListOpenIDConnectProviders(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListPolicies(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListPoliciesGrantingServiceAccess(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListPolicyTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListPolicyVersions(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListRolePolicies(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListRoleTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListRoles(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListSAMLProviderTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListSAMLProviders(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListServerCertificateTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListServerCertificates(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListServiceSpecificCredentials(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListSigningCertificates(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListSSHPublicKeys(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListUserPolicies(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListUserTags(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListUsers(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ListVirtualMFADevices(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::PutGroupPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::PutRolePermissionsBoundary(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::PutRolePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::PutUserPermissionsBoundary(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::PutUserPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::RemoveClientIDFromOpenIDConnectProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::RemoveRoleFromInstanceProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::RemoveUserFromGroup(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ResetServiceSpecificCredential(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::ResyncMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::SetDefaultPolicyVersion(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::SetSecurityTokenServicePreferences(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::SimulateCustomPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::SimulatePrincipalPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagInstanceProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagOpenIDConnectProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagSAMLProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagServerCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::TagUser(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagInstanceProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagMFADevice(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagOpenIDConnectProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagSAMLProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagServerCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UntagUser(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateAccessKey(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateAccountPasswordPolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateAssumeRolePolicy(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateGroup(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateLoginProfile(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateOpenIDConnectProviderThumbprint(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateRole(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateRoleDescription(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateSAMLProvider(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateServerCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateServiceSpecificCredential(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateSigningCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateSSHPublicKey(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UpdateUser(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UploadServerCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UploadSigningCertificate(request) => handle_action_with_tx(&db, &ctx, request).await,
        AwsRequest::UploadSSHPublicKey(request) => handle_action_with_tx(&db, &ctx, request).await,
    };
    let output: Result<XmlResponse, ApiError> = output.map_err(|error| match error {
        ActionError::Service { kind, msg } => {
            {
                use ::tracing::__macro_support::Callsite   as _;
                static __CALLSITE: ::tracing::callsite::DefaultCallsite = {
                    static META: ::tracing::Metadata<'static> = {
                        ::tracing_core::metadata::Metadata::new(
                            ::tracing::__macro_support::concat!(
                            "event ",
                            file!( ),
                            ":",
                            line!( )
                            ),
                            module_path!( ),
                            ::tracing::Level::ERROR,
                            ::core::option::Option::Some(file!( )),
                            ::core::option::Option::Some(1),
                            ::core::option::Option::Some(module_path!( )),
                            ::tracing_core::field::FieldSet::new(&["message"], ::tracing_core::callsite::Identifier((&__CALLSITE))),
                            ::tracing::metadata::Kind::EVENT,
                        )
                    };
                    ::tracing::callsite::DefaultCallsite::new(&META)
                };
                let enabled = ::tracing::Level::ERROR <= ::tracing::level_filters::STATIC_MAX_LEVEL
                    && ::tracing::Level::ERROR <= ::tracing::level_filters::LevelFilter::current() && {
                    let interest = __CALLSITE.interest();
                    !interest.is_never() && ::tracing::__macro_support::__is_enabled(__CALLSITE.metadata(), interest)
                };
                if enabled {
                    (|value_set: ::tracing::field::ValueSet| {
                        let meta = __CALLSITE.metadata();

                        ::tracing::Event::dispatch(
                            meta,
                            &value_set,
                        );
                        if match ::tracing::Level::ERROR {
                            ::tracing::Level::ERROR => ::tracing::log::Level::Error,
                            ::tracing::Level::WARN => ::tracing::log::Level::Warn,
                            ::tracing::Level::INFO => ::tracing::log::Level::Info,
                            ::tracing::Level::DEBUG => ::tracing::log::Level::Debug,
                            _ => ::tracing::log::Level::Trace,
                        } <= ::tracing::log::STATIC_MAX_LEVEL {
                            if !::tracing::dispatcher::has_been_set() {
                                {
                                    use ::tracing::log;
                                    let level = match ::tracing::Level::ERROR {
                                        ::tracing::Level::ERROR => ::tracing::log::Level::Error,
                                        ::tracing::Level::WARN => ::tracing::log::Level::Warn,
                                        ::tracing::Level::INFO => ::tracing::log::Level::Info,
                                        ::tracing::Level::DEBUG => ::tracing::log::Level::Debug,
                                        _ => ::tracing::log::Level::Trace,
                                    };
                                    if level <= log::max_level() {
                                        let meta = __CALLSITE.metadata();
                                        let log_meta = log::Metadata::builder()
                                            .level(level)
                                            .target(meta.target())
                                            .build();
                                        let logger = log::logger();
                                        if logger.enabled(&log_meta) {
                                            ::tracing::__macro_support::__tracing_log(meta, logger, log_meta, (&value_set
                                            ))
                                        }
                                    }
                                }
                            } else {
                                {}
                            }
                        } else {
                            {}
                        }
                    })({
                        #[allow(unused_imports)]
                        use ::tracing::field::{debug, display, Value};
                        let mut iter = (__CALLSITE.metadata().fields()).iter();
                        (__CALLSITE.metadata().fields()).value_set(&[(&(::core::iter::Iterator::next(&mut iter).expect("FieldSet corrupted (this is a bug)")), ::core::option::Option::Some(&::core::format_args!("Failed to execute operation. Error message: {}", msg
                        ) as &dyn Value))])
                    });
                } else {
                    if match ::tracing::Level::ERROR {
                        ::tracing::Level::ERROR => ::tracing::log::Level::Error,
                        ::tracing::Level::WARN => ::tracing::log::Level::Warn,
                        ::tracing::Level::INFO => ::tracing::log::Level::Info,
                        ::tracing::Level::DEBUG => ::tracing::log::Level::Debug,
                        _ => ::tracing::log::Level::Trace,
                    } <= ::tracing::log::STATIC_MAX_LEVEL {
                        if !::tracing::dispatcher::has_been_set() {
                            {
                                use ::tracing::log;
                                let level = match ::tracing::Level::ERROR {
                                    ::tracing::Level::ERROR => ::tracing::log::Level::Error,
                                    ::tracing::Level::WARN => ::tracing::log::Level::Warn,
                                    ::tracing::Level::INFO => ::tracing::log::Level::Info,
                                    ::tracing::Level::DEBUG => ::tracing::log::Level::Debug,
                                    _ => ::tracing::log::Level::Trace,
                                };
                                if level <= log::max_level() {
                                    let meta = __CALLSITE.metadata();
                                    let log_meta = log::Metadata::builder()
                                        .level(level)
                                        .target(meta.target())
                                        .build();
                                    let logger = log::logger();
                                    if logger.enabled(&log_meta) {
                                        ::tracing::__macro_support::__tracing_log(meta, logger, log_meta, (&{
                                            #[allow(unused_imports)]
                                            use ::tracing::field::{debug, display, Value};
                                            let mut iter = (__CALLSITE.metadata().fields()).iter();
                                            (__CALLSITE.metadata().fields()).value_set(&[(&(::core::iter::Iterator::next(&mut iter).expect("FieldSet corrupted (this is a bug)")), ::core::option::Option::Some(&::core::format_args!("Failed to execute operation. Error message: {}", msg
                                            ) as &dyn Value))])
                                        }
                                        ))
                                    }
                                }
                            }
                        } else {
                            {}
                        }
                    } else {
                        {}
                    }
                }
            }
            ApiError::new(kind, &msg, &ctx.aws_request_id)
        }
        ActionError::Validation(error) => ApiError::from_validation_error(&error, &ctx.aws_request_id)
    });
    match output {
        Ok(body) => {
            Response::builder()
                .header(CONTENT_TYPE_HEADER, CONTENT_TYPE_HEADER_VALUE)
                .status(StatusCode::OK)
                .body(body.to_owned())
                .unwrap()
        }
        Err(err) => {
            let error_code = err.kind.status_code();
            let body: XmlResponse = err.into();
            Response::builder()
                .header(CONTENT_TYPE_HEADER, CONTENT_TYPE_HEADER_VALUE)
                .status(error_code)
                .body(body.to_owned())
                .unwrap()
        }
    }
}
async fn handle_action_with_tx(db: &LocalDb, ctx: &OperationCtx, action: impl Action) -> Result<XmlResponse, ActionError> {
    let mut tx = db.new_tx().await?;
    let response = action.execute(&mut tx, ctx)
        .await
        .map(|out| out.into())?;
    tx.commit().await?;
    Ok(response)
}
impl Action for AddClientIdToOpenIdConnectProviderRequest {
    type Output = OutputWrapper<AddClientIdToOpenIdConnectProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::add_client_id_to_open_id_connect_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for AddRoleToInstanceProfileRequest {
    type Output = OutputWrapper<AddRoleToInstanceProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::add_role_to_instance_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for AddUserToGroupRequest {
    type Output = OutputWrapper<AddUserToGroupOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::add_user_to_group(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for AttachGroupPolicyRequest {
    type Output = OutputWrapper<AttachGroupPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::attach_group_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for AttachRolePolicyRequest {
    type Output = OutputWrapper<AttachRolePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::attach_role_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for AttachUserPolicyRequest {
    type Output = OutputWrapper<AttachUserPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::attach_user_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ChangePasswordRequest {
    type Output = OutputWrapper<ChangePasswordOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::login_profile::change_password(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateAccessKeyRequest {
    type Output = OutputWrapper<CreateAccessKeyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::access_key::create_access_key(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateAccountAliasRequest {
    type Output = OutputWrapper<CreateAccountAliasOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account_alias::create_account_alias(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateServiceLinkedRoleRequest {
    type Output = OutputWrapper<CreateServiceLinkedRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_linked_role::create_service_linked_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateServiceSpecificCredentialRequest {
    type Output = OutputWrapper<CreateServiceSpecificCredentialOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_specific_credential::create_service_specific_credential(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateGroupRequest {
    type Output = OutputWrapper<CreateGroupOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::create_group(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateInstanceProfileRequest {
    type Output = OutputWrapper<CreateInstanceProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::create_instance_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateLoginProfileRequest {
    type Output = OutputWrapper<CreateLoginProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::login_profile::create_login_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateOpenIdConnectProviderRequest {
    type Output = OutputWrapper<CreateOpenIdConnectProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::create_open_id_connect_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreatePolicyRequest {
    type Output = OutputWrapper<CreatePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::create_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreatePolicyVersionRequest {
    type Output = OutputWrapper<CreatePolicyVersionOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::create_policy_version(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateRoleRequest {
    type Output = OutputWrapper<CreateRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::create_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateSamlProviderRequest {
    type Output = OutputWrapper<CreateSamlProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::create_saml_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateUserRequest {
    type Output = OutputWrapper<CreateUserOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::create_user(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for CreateVirtualMfaDeviceRequest {
    type Output = OutputWrapper<CreateVirtualMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::create_virtual_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeactivateMfaDeviceRequest {
    type Output = OutputWrapper<DeactivateMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::deactivate_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteAccessKeyRequest {
    type Output = OutputWrapper<DeleteAccessKeyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::access_key::delete_access_key(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteAccountAliasRequest {
    type Output = OutputWrapper<DeleteAccountAliasOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account_alias::delete_account_alias(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteAccountPasswordPolicyRequest {
    type Output = OutputWrapper<DeleteAccountPasswordPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account_password_policy::delete_account_password_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteGroupRequest {
    type Output = OutputWrapper<DeleteGroupOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::delete_group(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteGroupPolicyRequest {
    type Output = OutputWrapper<DeleteGroupPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::delete_group_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteInstanceProfileRequest {
    type Output = OutputWrapper<DeleteInstanceProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::delete_instance_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteLoginProfileRequest {
    type Output = OutputWrapper<DeleteLoginProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::login_profile::delete_login_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteOpenIdConnectProviderRequest {
    type Output = OutputWrapper<DeleteOpenIdConnectProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::delete_open_id_connect_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeletePolicyRequest {
    type Output = OutputWrapper<DeletePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::delete_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeletePolicyVersionRequest {
    type Output = OutputWrapper<DeletePolicyVersionOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::delete_policy_version(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteRoleRequest {
    type Output = OutputWrapper<DeleteRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::delete_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteRolePermissionsBoundaryRequest {
    type Output = OutputWrapper<DeleteRolePermissionsBoundaryOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::delete_role_permissions_boundary(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteRolePolicyRequest {
    type Output = OutputWrapper<DeleteRolePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::delete_role_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteSamlProviderRequest {
    type Output = OutputWrapper<DeleteSamlProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::delete_saml_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteServerCertificateRequest {
    type Output = OutputWrapper<DeleteServerCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::delete_server_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteServiceLinkedRoleRequest {
    type Output = OutputWrapper<DeleteServiceLinkedRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_linked_role::delete_service_linked_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteServiceSpecificCredentialRequest {
    type Output = OutputWrapper<DeleteServiceSpecificCredentialOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_specific_credential::delete_service_specific_credential(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteSigningCertificateRequest {
    type Output = OutputWrapper<DeleteSigningCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::signing_certificate::delete_signing_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteSshPublicKeyRequest {
    type Output = OutputWrapper<DeleteSshPublicKeyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::ssh_public_key::delete_ssh_public_key(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteUserRequest {
    type Output = OutputWrapper<DeleteUserOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::delete_user(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteUserPermissionsBoundaryRequest {
    type Output = OutputWrapper<DeleteUserPermissionsBoundaryOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::delete_user_permissions_boundary(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteUserPolicyRequest {
    type Output = OutputWrapper<DeleteUserPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::delete_user_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DeleteVirtualMfaDeviceRequest {
    type Output = OutputWrapper<DeleteVirtualMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::delete_virtual_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DetachGroupPolicyRequest {
    type Output = OutputWrapper<DetachGroupPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::detach_group_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DetachRolePolicyRequest {
    type Output = OutputWrapper<DetachRolePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::detach_role_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for DetachUserPolicyRequest {
    type Output = OutputWrapper<DetachUserPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::detach_user_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for EnableMfaDeviceRequest {
    type Output = OutputWrapper<EnableMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::enable_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GenerateCredentialReportRequest {
    type Output = OutputWrapper<GenerateCredentialReportOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::report::generate_credential_report(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GenerateOrganizationsAccessReportRequest {
    type Output = OutputWrapper<GenerateOrganizationsAccessReportOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::report::generate_organizations_access_report(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GenerateServiceLastAccessedDetailsRequest {
    type Output = OutputWrapper<GenerateServiceLastAccessedDetailsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::access_details::generate_service_last_accessed_details(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetAccessKeyLastUsedRequest {
    type Output = OutputWrapper<GetAccessKeyLastUsedOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::access_details::get_access_key_last_used(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetAccountAuthorizationDetailsRequest {
    type Output = OutputWrapper<GetAccountAuthorizationDetailsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account::get_account_authorization_details(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetAccountPasswordPolicyRequest {
    type Output = OutputWrapper<GetAccountPasswordPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account::get_account_password_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetAccountSummaryRequest {
    type Output = OutputWrapper<GetAccountSummaryOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account::get_account_summary(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetContextKeysForCustomPolicyRequest {
    type Output = OutputWrapper<GetContextKeysForCustomPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::get_context_keys_for_custom_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetContextKeysForPrincipalPolicyRequest {
    type Output = OutputWrapper<GetContextKeysForPrincipalPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::get_context_keys_for_principal_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetCredentialReportRequest {
    type Output = OutputWrapper<GetCredentialReportOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::report::get_credential_report(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetGroupRequest {
    type Output = OutputWrapper<GetGroupOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::get_group(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetGroupPolicyRequest {
    type Output = OutputWrapper<GetGroupPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::get_group_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetInstanceProfileRequest {
    type Output = OutputWrapper<GetInstanceProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::get_instance_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetLoginProfileRequest {
    type Output = OutputWrapper<GetLoginProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::login_profile::get_login_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetMfaDeviceRequest {
    type Output = OutputWrapper<GetMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::get_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetOpenIdConnectProviderRequest {
    type Output = OutputWrapper<GetOpenIdConnectProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::get_open_id_connect_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetOrganizationsAccessReportRequest {
    type Output = OutputWrapper<GetOrganizationsAccessReportOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::report::get_organizations_access_report(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetPolicyRequest {
    type Output = OutputWrapper<GetPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::get_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetPolicyVersionRequest {
    type Output = OutputWrapper<GetPolicyVersionOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::get_policy_version(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetRoleRequest {
    type Output = OutputWrapper<GetRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::get_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetRolePolicyRequest {
    type Output = OutputWrapper<GetRolePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::get_role_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetSamlProviderRequest {
    type Output = OutputWrapper<GetSamlProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::get_saml_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetServerCertificateRequest {
    type Output = OutputWrapper<GetServerCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::get_server_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetServiceLastAccessedDetailsRequest {
    type Output = OutputWrapper<GetServiceLastAccessedDetailsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_last_accessed_details::get_service_last_accessed_details(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetServiceLastAccessedDetailsWithEntitiesRequest {
    type Output = OutputWrapper<GetServiceLastAccessedDetailsWithEntitiesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_last_accessed_details::get_service_last_accessed_details_with_entities(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetServiceLinkedRoleDeletionStatusRequest {
    type Output = OutputWrapper<GetServiceLinkedRoleDeletionStatusOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_linked_role::get_service_linked_role_deletion_status(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetSshPublicKeyRequest {
    type Output = OutputWrapper<GetSshPublicKeyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::ssh_public_key::get_ssh_public_key(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetUserRequest {
    type Output = OutputWrapper<GetUserOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::get_user(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for GetUserPolicyRequest {
    type Output = OutputWrapper<GetUserPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::get_user_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListAccessKeysRequest {
    type Output = OutputWrapper<ListAccessKeysOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::access_key::list_access_keys(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListAccountAliasesRequest {
    type Output = OutputWrapper<ListAccountAliasesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account_alias::list_account_aliases(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListAttachedGroupPoliciesRequest {
    type Output = OutputWrapper<ListAttachedGroupPoliciesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::list_attached_group_policies(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListAttachedRolePoliciesRequest {
    type Output = OutputWrapper<ListAttachedRolePoliciesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::list_attached_role_policies(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListAttachedUserPoliciesRequest {
    type Output = OutputWrapper<ListAttachedUserPoliciesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::list_attached_user_policies(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListEntitiesForPolicyRequest {
    type Output = OutputWrapper<ListEntitiesForPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::list_entities_for_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListGroupPoliciesRequest {
    type Output = OutputWrapper<ListGroupPoliciesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::list_group_policies(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListGroupsRequest {
    type Output = OutputWrapper<ListGroupsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::list_groups(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListGroupsForUserRequest {
    type Output = OutputWrapper<ListGroupsForUserOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::list_groups_for_user(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListInstanceProfileTagsRequest {
    type Output = OutputWrapper<ListInstanceProfileTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::list_instance_profile_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListInstanceProfilesRequest {
    type Output = OutputWrapper<ListInstanceProfilesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::list_instance_profiles(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListInstanceProfilesForRoleRequest {
    type Output = OutputWrapper<ListInstanceProfilesForRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::list_instance_profiles_for_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListMfaDeviceTagsRequest {
    type Output = OutputWrapper<ListMfaDeviceTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::list_mfa_device_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListMfaDevicesRequest {
    type Output = OutputWrapper<ListMfaDevicesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::list_mfa_devices(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListOpenIdConnectProviderTagsRequest {
    type Output = OutputWrapper<ListOpenIdConnectProviderTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::list_open_id_connect_provider_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListOpenIdConnectProvidersRequest {
    type Output = OutputWrapper<ListOpenIdConnectProvidersOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::list_open_id_connect_providers(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListPoliciesRequest {
    type Output = OutputWrapper<ListPoliciesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::list_policies(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListPoliciesGrantingServiceAccessRequest {
    type Output = OutputWrapper<ListPoliciesGrantingServiceAccessOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::list_policies_granting_service_access(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListPolicyTagsRequest {
    type Output = OutputWrapper<ListPolicyTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::list_policy_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListPolicyVersionsRequest {
    type Output = OutputWrapper<ListPolicyVersionsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::list_policy_versions(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListRolePoliciesRequest {
    type Output = OutputWrapper<ListRolePoliciesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::list_role_policies(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListRoleTagsRequest {
    type Output = OutputWrapper<ListRoleTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::list_role_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListRolesRequest {
    type Output = OutputWrapper<ListRolesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::list_roles(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListSamlProviderTagsRequest {
    type Output = OutputWrapper<ListSamlProviderTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::list_saml_provider_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListSamlProvidersRequest {
    type Output = OutputWrapper<ListSamlProvidersOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::list_saml_providers(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListServerCertificateTagsRequest {
    type Output = OutputWrapper<ListServerCertificateTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::list_server_certificate_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListServerCertificatesRequest {
    type Output = OutputWrapper<ListServerCertificatesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::list_server_certificates(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListServiceSpecificCredentialsRequest {
    type Output = OutputWrapper<ListServiceSpecificCredentialsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_specific_credential::list_service_specific_credentials(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListSigningCertificatesRequest {
    type Output = OutputWrapper<ListSigningCertificatesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::signing_certificate::list_signing_certificates(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListSshPublicKeysRequest {
    type Output = OutputWrapper<ListSshPublicKeysOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::ssh_public_key::list_ssh_public_keys(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListUserPoliciesRequest {
    type Output = OutputWrapper<ListUserPoliciesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::list_user_policies(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListUserTagsRequest {
    type Output = OutputWrapper<ListUserTagsOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::list_user_tags(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListUsersRequest {
    type Output = OutputWrapper<ListUsersOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::list_users(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ListVirtualMfaDevicesRequest {
    type Output = OutputWrapper<ListVirtualMfaDevicesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::list_virtual_mfa_devices(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for PutGroupPolicyRequest {
    type Output = OutputWrapper<PutGroupPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::put_group_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for PutRolePermissionsBoundaryRequest {
    type Output = OutputWrapper<PutRolePermissionsBoundaryOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::put_role_permissions_boundary(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for PutRolePolicyRequest {
    type Output = OutputWrapper<PutRolePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::put_role_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for PutUserPermissionsBoundaryRequest {
    type Output = OutputWrapper<PutUserPermissionsBoundaryOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::put_user_permissions_boundary(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for PutUserPolicyRequest {
    type Output = OutputWrapper<PutUserPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::put_user_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for RemoveClientIdFromOpenIdConnectProviderRequest {
    type Output = OutputWrapper<RemoveClientIdFromOpenIdConnectProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::remove_client_id_from_open_id_connect_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for RemoveRoleFromInstanceProfileRequest {
    type Output = OutputWrapper<RemoveRoleFromInstanceProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::remove_role_from_instance_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for RemoveUserFromGroupRequest {
    type Output = OutputWrapper<RemoveUserFromGroupOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::remove_user_from_group(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ResetServiceSpecificCredentialRequest {
    type Output = OutputWrapper<ResetServiceSpecificCredentialOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_specific_credential::reset_service_specific_credential(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for ResyncMfaDeviceRequest {
    type Output = OutputWrapper<ResyncMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::resync_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for SetDefaultPolicyVersionRequest {
    type Output = OutputWrapper<SetDefaultPolicyVersionOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::set_default_policy_version(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for SetSecurityTokenServicePreferencesRequest {
    type Output = OutputWrapper<SetSecurityTokenServicePreferencesOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::security_token::set_security_token_service_preferences(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for SimulateCustomPolicyRequest {
    type Output = OutputWrapper<SimulateCustomPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::simulate::simulate_custom_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for SimulatePrincipalPolicyRequest {
    type Output = OutputWrapper<SimulatePrincipalPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::simulate::simulate_principal_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagInstanceProfileRequest {
    type Output = OutputWrapper<TagInstanceProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::tag_instance_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagMfaDeviceRequest {
    type Output = OutputWrapper<TagMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::tag_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagOpenIdConnectProviderRequest {
    type Output = OutputWrapper<TagOpenIdConnectProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::tag_open_id_connect_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagPolicyRequest {
    type Output = OutputWrapper<TagPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::tag_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagRoleRequest {
    type Output = OutputWrapper<TagRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::tag_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagSamlProviderRequest {
    type Output = OutputWrapper<TagSamlProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::tag_saml_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagServerCertificateRequest {
    type Output = OutputWrapper<TagServerCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::tag_server_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for TagUserRequest {
    type Output = OutputWrapper<TagUserOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::tag_user(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagInstanceProfileRequest {
    type Output = OutputWrapper<UntagInstanceProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::instance_profile::untag_instance_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagMfaDeviceRequest {
    type Output = OutputWrapper<UntagMfaDeviceOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::mfa_device::untag_mfa_device(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagOpenIdConnectProviderRequest {
    type Output = OutputWrapper<UntagOpenIdConnectProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::untag_open_id_connect_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagPolicyRequest {
    type Output = OutputWrapper<UntagPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::policy::untag_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagRoleRequest {
    type Output = OutputWrapper<UntagRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::untag_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagSamlProviderRequest {
    type Output = OutputWrapper<UntagSamlProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::untag_saml_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagServerCertificateRequest {
    type Output = OutputWrapper<UntagServerCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::untag_server_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UntagUserRequest {
    type Output = OutputWrapper<UntagUserOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::untag_user(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateAccessKeyRequest {
    type Output = OutputWrapper<UpdateAccessKeyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::access_key::update_access_key(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateAccountPasswordPolicyRequest {
    type Output = OutputWrapper<UpdateAccountPasswordPolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::account_password_policy::update_account_password_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateAssumeRolePolicyRequest {
    type Output = OutputWrapper<UpdateAssumeRolePolicyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::update_assume_role_policy(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateGroupRequest {
    type Output = OutputWrapper<UpdateGroupOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::group::update_group(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateLoginProfileRequest {
    type Output = OutputWrapper<UpdateLoginProfileOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::login_profile::update_login_profile(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateOpenIdConnectProviderThumbprintRequest {
    type Output = OutputWrapper<UpdateOpenIdConnectProviderThumbprintOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::open_id_connect_provider::update_open_id_connect_provider_thumbprint(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateRoleRequest {
    type Output = OutputWrapper<UpdateRoleOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::update_role(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateRoleDescriptionRequest {
    type Output = OutputWrapper<UpdateRoleDescriptionOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::role::update_role_description(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateSamlProviderRequest {
    type Output = OutputWrapper<UpdateSamlProviderOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::saml_provider::update_saml_provider(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateServerCertificateRequest {
    type Output = OutputWrapper<UpdateServerCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::update_server_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateServiceSpecificCredentialRequest {
    type Output = OutputWrapper<UpdateServiceSpecificCredentialOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::service_specific_credential::update_service_specific_credential(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateSigningCertificateRequest {
    type Output = OutputWrapper<UpdateSigningCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::signing_certificate::update_signing_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateSshPublicKeyRequest {
    type Output = OutputWrapper<UpdateSshPublicKeyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::ssh_public_key::update_ssh_public_key(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UpdateUserRequest {
    type Output = OutputWrapper<UpdateUserOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::user::update_user(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UploadServerCertificateRequest {
    type Output = OutputWrapper<UploadServerCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::server_certificate::upload_server_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UploadSigningCertificateRequest {
    type Output = OutputWrapper<UploadSigningCertificateOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::signing_certificate::upload_signing_certificate(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
impl Action for UploadSshPublicKeyRequest {
    type Output = OutputWrapper<UploadSshPublicKeyOutput>;
    async fn execute<'a>(&self, tx: &mut Transaction<'a, Sqlite>, ctx: &OperationCtx) -> Result<Self::Output, ActionError> {
        let output = crate::http::aws::iam::operations::ssh_public_key::upload_ssh_public_key(tx, &ctx, self).await?;
        Ok(OutputWrapper::new(output, &ctx.aws_request_id))
    }
}
```