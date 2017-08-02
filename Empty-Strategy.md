```JavaScript
'use strict';

import Permission from 'gelert/build/types/permission';
import Role from 'gelert/build/types/role';

/**
 * Gelert.
 * Permissions done simply.
 *
 * @author Kieron Wiltshire <kieron.wiltshire@outlook.com>
 */
export default class EmptyStorageStrategy {

  /**
   * Create a new {EmptyStorageStrategy} instance.
   */
  constructor() {
    // TODO:
  }

  /**
   * Create and persist a new role.
   *
   * @param {object} params
   * @returns {Role}
   */
  async createRole(params) {
    // TODO:
    return Promise.resolve(r);
  }

  /**
   * Retrieve all of the permission roles.
   *
   * @returns {Array}
   */
  async getRoles() {
    // TODO:
    return Promise.resolve(this._cache.roles);
  }

  /**
   * Retrieve a role by it's identifier.
   *
   * @param {string|number} id
   * @returns {Role}
   */
  async getRoleById(id) {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Retrieve a role by it's name.
   *
   * @param {string} name
   * @returns {Role}
   */
  async getRoleByName(name) {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Save the role.
   *
   * @returns {boolean} true if the role was saved successfully
   */
  async saveRole(role) {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Delete the role.
   *
   * @returns {boolean} true if the permission was saved successfully
   */
  async deleteRole(role) {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Create and persist a new permission.
   *
   * @param {object} params
   * @returns {Permission}
   */
  async createPermission(params) {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Retrieve all of the permissions.
   *
   * @returns {Array}
   */
  async getPermissions() {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Retrieve a permission by it's identifier.
   *
   * @param {string|number} id
   * @returns {Role}
   */
  async getPermissionById(id) {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Retrieve a permission by it's name.
   *
   * @param {string} name
   * @returns {Role}
   */
  async getPermissionByName(name) {
    // TODO:
    return Promise.resolve(/**/);
  }

  /**
   * Save the permission.
   *
   * @returns {boolean} true if the permission was saved successfully
   */
  async savePermission(permission) {
    // TODO:
    return Promise.resolve();
  }

  /**
   * Delete the permission.
   *
   * @returns {boolean} true if the permission was saved successfully
   */
  async deletePermission(permission) {
    // TODO:
    return Promise.resolve();
  }

}
```