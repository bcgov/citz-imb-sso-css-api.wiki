# `TypeScript Types`

These are the TypeScript types available within the package.

```TypeScript
declare const getIntegration: () => Promise<any>;

declare const getRoles: () => Promise<any>;
declare const createRole: (roleName: string) => Promise<any>;
declare const getRole: (roleName: string) => Promise<any>;
declare const updateRole: (roleName: string, newRoleName: string) => Promise<any>;
declare const deleteRole: (roleName: string) => Promise<any>;
declare const getRoleComposites: (roleName: string) => Promise<any>;
declare const addRoleComposite: (roleName: string, newCompositeRole: string) => Promise<any>;
declare const getRoleComposite: (roleName: string, compositeRoleName: string) => Promise<any>;
declare const deleteRoleComposite: (roleName: string, compositeRoleName: string) => Promise<any>;

declare const getUserRoles: (username: string) => Promise<any>;
declare const assignUserRoles: (username: string, roleNames: string[]) => Promise<any>;
declare const getUsersWithRole: (roleName: string, page?: number, maxCount?: number) => Promise<any>;
declare const unassignUserRole: (username: string, roleName: string) => Promise<any>;

declare const getIDIRUsers: (query: IDIRUserQuery) => Promise<any>;
declare const getAzureIDIRUsers: (query: IDIRUserQuery) => Promise<any>;
declare const getGitHubBCGovUsers: (query: GitHubUserQuery) => Promise<any>;
declare const getGitHubPublicUsers: (query: GitHubUserQuery) => Promise<any>;
declare const getBasicBCeIDUser: (guid: string) => Promise<any>;
declare const getBusinessBCeIDUser: (guid: string) => Promise<any>;
declare const getBothBCeIDUser: (guid: string) => Promise<any>;

type IDIRUserQuery = {
    firstName?: string;
    lastName?: string;
    email?: string;
    guid?: string;
};

type GitHubUserQuery = {
    name?: string;
    login?: string;
    email?: string;
    guid?: string;
};
```

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-css-api/wiki)  
[Previous Page - Module Exports](https://github.com/bcgov/citz-imb-sso-css-api/wiki/05-Module-Exports)  
[Next Page - SSO Settings & CSS API Account](https://github.com/bcgov/citz-imb-sso-css-api/wiki/07-SSO-Settings-&-CSS-API-Account)