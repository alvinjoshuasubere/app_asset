<template>
  <div>
    <div v-if="initialLoading" class="aims-page-loader" role="status" aria-live="polite">
      <div class="aims-page-loader-content"><b-spinner variant="primary" label="Loading" /><strong>Loading All Assets...</strong><small>Preparing asset records and filters</small></div>
    </div>
    <!-- Employee Selection Modal -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-employee-selection"
      size="lg"
    
      modal-class="aims-entry-modal"
      scrollable
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="users" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Select Employee</span>
            <span class="modal-title-desc"
              >Choose an employee from the list below</span
            >
          </div>
        </div>
      </template>
      <b-container fluid>
        <b-row class="mb-3">
          <b-col cols="12">
            <b-form-group label-size="sm" label="Search Employee">
              <b-form-input
                v-model="employeeFilter"
                type="search"
                placeholder="Type to search employees..."
                debounce="300"
                size="sm"
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>
        <b-row>
          <b-col cols="12">
            <b-table
              id="employeeTable"
              ref="employeeTable"
              class="tableAsset"
              style="font-size: 12px"
              head-variant="light"
              show-empty
              stacked="md"
              small
              sticky-header
              no-border-collapse
              hover
              selectable
              select-mode="single"
              :items="filteredEmployees"
              :fields="employeeFields"
              :busy.sync="isEmployeeBusy"
              :per-page="employeePerPage"
              :current-page="employeeCurrentPage"
              @row-selected="onEmployeeSelected"
            >
              <template #table-busy>
                <div class="text-center text-secondary my-2">
                  <b-spinner class="align-middle"></b-spinner>
                  <strong>&nbsp;Loading...</strong>
                </div>
              </template>
            </b-table>
            <b-pagination
              v-model="employeeCurrentPage"
              :total-rows="filteredEmployees.length"
              :per-page="employeePerPage"
              pills
              align="center"
              size="sm"
              class="mt-3"
            ></b-pagination>
          </b-col>
        </b-row>
      </b-container>
      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button size="sm" class="greyBtn" @click="closeEmployeeModal">
            Cancel
          </b-button>
        </div>
      </template>
    </b-modal>

    <!-- ============================================================ -->
    <!-- View Details Modal                                           -->
    <!-- ============================================================ -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-asset-details"
      size="xl"
      @close="closeModalView"
    
      modal-class="aims-entry-modal"
      scrollable
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="circle-info" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Asset Item Details</span>
            <span class="modal-title-desc"
              >View comprehensive asset information</span
            >
          </div>
        </div>
      </template>
      <b-container fluid class="inventory-entry-form">
        <!-- Asset Details Section -->
        <div class="asset-details-section">
          <div class="asset-details-header">
            <div>
              <p class="property-no mb-1">{{ assetDetails.PropertyNo || "—" }}</p>
              <p class="asset-description-secondary mb-1">{{ assetDetails.Description || "—" }}</p>
              <span class="text-muted small">{{ assetDetails.OfficeName || assetDetails.Office || "No office assigned" }}</span>
            </div>
            <b-badge variant="primary" class="date-badge">
              <template v-if="assetDetails.date_validity">
                Warranty: {{ formatDate(assetDetails.date_validity) }}
              </template>
              <template v-else>No warranty date</template>
            </b-badge>
          </div>
          <div class="asset-detail-grid aims-detail-grid">
            <div class="detail-cell">
              <span class="detail-label">General Account</span>
              <span class="detail-value">{{ assetDetails.AccountTitle || "—" }}</span>
            </div>
            <div class="detail-cell">
              <span class="detail-label">Category</span>
              <span class="detail-value">{{ assetDetails.Category || "—" }}</span>
            </div>
            <div class="detail-cell">
              <span class="detail-label">Subcategory</span>
              <span class="detail-value">{{ assetDetails.Subcategory || "—" }}</span>
            </div>
            <div class="detail-cell">
              <span class="detail-label">Date Acquired</span>
              <span class="detail-value">{{ formatDate(assetDetails.DateAcquired) || "—" }}</span>
            </div>
            <div class="detail-cell">
              <span class="detail-label">Unit Cost</span>
              <span class="detail-value">{{ formatCurrency(assetDetails.UnitCost) || "—" }}</span>
            </div>
            <div class="detail-cell">
              <span class="detail-label">Status</span>
              <span class="detail-value">{{ assetDetails.Status || "—" }}</span>
            </div>
          </div>
        </div>

        <div class="asset-action-bar assignment-actions">
          <b-button v-if="!isAssetAssigned(assetDetails)" size="sm" variant="success" @click="showAssignNewSection"><font-awesome-icon icon="user-plus" class="mr-1" />Assign Asset</b-button>
          <template v-else>
            <b-button size="sm" variant="primary" @click="showTransferSection">Transfer</b-button>
            <b-button size="sm" variant="outline-danger" @click="showUnassignSection">Unassign</b-button>
          </template>
          <b-button v-if="associatedIctAssets.length > 0" size="sm" variant="outline-primary" @click="openAssociatedIctModal">Associated ICT ({{ associatedIctAssets.length }})</b-button>
        </div>

        <!-- Current Assignment Info -->
        <div class="assignment-section" v-if="isAssetAssigned(assetDetails)">
          <div class="section-header mb-2">
            <i class="fas fa-clipboard-list"></i>
            <span class="section-title">Current Assignment</span>
          </div>
          <table class="asset-detail-table">
            <tbody>
              <tr>
                <th>Accountable Employee</th>
                <td>{{ assetDetails.EmployeeAssigned || "—" }}</td>
                <th>Actual User</th>
                <td>{{ assetDetails.EmployeeUser || "—" }}</td>
              </tr>
              <tr>
                <th>Department</th>
                <td>{{ assetDetails.OfficeName || assetDetails.Office || "—" }}</td>
                <th>Location</th>
                <td>{{ assetDetails.Location || "—" }}</td>
              </tr>
              <tr>
                <th>Status</th>
                <td colspan="3">
                  <b-badge :variant="assetDetails.IsOutside ? 'warning' : 'success'" class="status-badge">
                    {{ assetDetails.IsOutside ? "OUTSIDE" : "ON PREMISES" }}
                  </b-badge>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-else class="assignment-section py-3 mb-2"><div class="section-header"><span class="section-title">Current Assignment</span><b-badge variant="secondary" class="ml-2">Unassigned</b-badge></div><p class="text-muted small mb-0">No current assignment. Select Assign Asset to assign an employee.</p></div>

        <!-- ── UNASSIGN PANEL ── -->
        <b-collapse id="panel-unassign" v-model="showUnassignPanel">
          <b-card bg-variant="light" class="mt-2 border-danger">
            <div class="section-header mb-3">
              <i class="fas fa-user-minus text-danger"></i>
              <span class="section-title text-danger ml-1">Unassign Asset</span>
            </div>
            <p class="text-muted small mb-3">
              You are about to unassign this asset from
              <strong>{{ assetDetails.EmployeeAssigned }}</strong
              >. Are you sure you want to remove the assignment from the
              selected asset?
            </p>
            <div class="text-right">
              <b-button
                size="sm"
                class="greyBtn mr-2"
                @click="showUnassignPanel = false"
                >Cancel</b-button
              >
              <b-button
                size="sm"
                variant="danger"
                @click="confirmUnassignAsset"
              >
                <font-awesome-icon icon="user-minus" class="mr-1" />Confirm
                Unassign
              </b-button>
            </div>
          </b-card>
        </b-collapse>

        <!-- ── ASSIGN PANEL ── -->
        <b-collapse id="panel-assign" v-model="showAssignPanel">
          <b-card bg-variant="light" class="mt-2 border-success">
            <div class="section-header mb-3">
              <i class="fas fa-user-plus text-success"></i>
              <span class="section-title text-success ml-1">Assign Asset</span>
            </div>
            <b-row>
              <b-col md="6">
                <b-form-group label-size="sm" class="mb-0">
                  <label class="d-flex align-items-center mb-1">
                    <small>Accountable Employee</small>
                    <b-form-checkbox
                      v-model="actionDetails.sameAsActualUser"
                      class="ml-2 mb-0"
                      size="sm"
                    >
                      Same as Actual User
                    </b-form-checkbox>
                  </label>
                  <b-input-group>
                    <b-form-input
                      v-model="actionDetails.accountableEmployee"
                      placeholder="Insert Accountable Employee/Officer Here . . ."
                    ></b-form-input>
                    <b-input-group-append>
                      <b-button
                        size="sm"
                        variant="primary"
                        @click="openEmployeeModalForAction('accountable')"
                      >
                        <font-awesome-icon icon="file" />
                      </b-button>
                    </b-input-group-append>
                  </b-input-group>
                </b-form-group>
              </b-col>
              <b-col md="6">
                <b-form-group label-size="sm" label="Actual User">
                  <b-input-group>
                    <b-form-input
                      v-model="actionDetails.actualUser"
                      placeholder="Insert Actual User Here . . ."
                    ></b-form-input>
                    <b-input-group-append>
                      <b-button
                        size="sm"
                        variant="primary"
                        @click="openEmployeeModalForAction('actual')"
                      >
                        <font-awesome-icon icon="file" />
                      </b-button>
                    </b-input-group-append>
                  </b-input-group>
                </b-form-group>
              </b-col>
            </b-row>
            <b-row>
              <b-col md="6">
                <b-form-group label-size="sm" label="Department Assigned">
                  <v-select
                    v-model="actionDetails.departmentAssigned"
                    :options="departmentOptions"
                    placeholder="- Select Office -"
                    :reduce="(option) => option.value"
                    label="text"
                    size="sm"
                    clearable
                    :close-on-select="true"
                    :append-to-body="true"
                    :calculate-position="withPopper"
                  />
                </b-form-group>
              </b-col>
              <b-col md="6">
                <b-form-group label-size="sm" label="Location">
                  <v-select
                    v-model="actionDetails.location"
                    :options="locationOptions"
                    placeholder="- Select Location -"
                    :reduce="(option) => option.value"
                    label="text"
                    size="sm"
                    clearable
                    :close-on-select="true"
                    :append-to-body="true"
                    :calculate-position="withPopper"
                  />
                </b-form-group>
              </b-col>
            </b-row>
            <b-row>
              <b-col md="6">
                <b-form-group label-size="sm" label="Asset's Condition">
                  <b-form-textarea
                    v-model="actionDetails.condition"
                    placeholder="Enter Condition Here (If Any)"
                    rows="3"
                    size="sm"
                  ></b-form-textarea>
                </b-form-group>
              </b-col>
              <b-col md="6">
                <b-form-group label-size="sm" label="Remarks">
                  <b-form-textarea
                    v-model="actionDetails.remarks"
                    placeholder="Enter Remarks Here (If Any)"
                    rows="3"
                    size="sm"
                  ></b-form-textarea>
                </b-form-group>
              </b-col>
            </b-row>
            <div class="text-right">
              <b-button
                size="sm"
                class="greyBtn mr-2"
                @click="showAssignPanel = false"
                >Cancel</b-button
              >
              <b-button
                size="sm"
                class="primaryBtn"
                @click="confirmAssignAsset"
              >
                <font-awesome-icon icon="user-plus" class="mr-1" />Confirm
                Assign
              </b-button>
            </div>
          </b-card>
        </b-collapse>

        <!-- ── TRANSFER PANEL ── -->
        <b-collapse id="panel-transfer" v-model="showTransferPanel">
          <b-card bg-variant="light" class="mt-2 border-primary">
            <div class="section-header mb-3">
              <i class="fas fa-right-left text-primary"></i>
              <span class="section-title text-primary ml-1"
                >Transfer Asset</span
              >
            </div>
            <p class="text-muted small mb-3">
              Transfer from
              <strong>{{ assetDetails.EmployeeAssigned }}</strong> to a new
              assignee.
            </p>
            <b-row>
              <b-col md="6">
                <b-form-group label-size="sm" class="mb-0">
                  <label class="d-flex align-items-center mb-1">
                    <small>Accountable Employee</small>
                    <b-form-checkbox
                      v-model="actionDetails.sameAsActualUser"
                      class="ml-2 mb-0"
                      size="sm"
                    >
                      Same as Actual User
                    </b-form-checkbox>
                  </label>
                  <b-input-group>
                    <b-form-input
                      v-model="actionDetails.accountableEmployee"
                      placeholder="Insert Accountable Employee/Officer Here . . ."
                    ></b-form-input>
                    <b-input-group-append>
                      <b-button
                        size="sm"
                        variant="primary"
                        @click="openEmployeeModalForAction('accountable')"
                      >
                        <font-awesome-icon icon="file" />
                      </b-button>
                    </b-input-group-append>
                  </b-input-group>
                </b-form-group>
              </b-col>
              <b-col md="6">
                <b-form-group label-size="sm" label="Actual User">
                  <b-input-group>
                    <b-form-input
                      v-model="actionDetails.actualUser"
                      placeholder="Insert Actual User Here . . ."
                    ></b-form-input>
                    <b-input-group-append>
                      <b-button
                        size="sm"
                        variant="primary"
                        @click="openEmployeeModalForAction('actual')"
                      >
                        <font-awesome-icon icon="file" />
                      </b-button>
                    </b-input-group-append>
                  </b-input-group>
                </b-form-group>
              </b-col>
            </b-row>
            <b-row>
              <b-col md="6">
                <b-form-group label-size="sm" label="New Department">
                  <v-select
                    v-model="actionDetails.departmentAssigned"
                    :options="departmentOptions"
                    placeholder="- Select Office -"
                    :reduce="(option) => option.value"
                    label="text"
                    size="sm"
                    clearable
                    :close-on-select="true"
                    :append-to-body="true"
                    :calculate-position="withPopper"
                  />
                </b-form-group>
              </b-col>
              <b-col md="6">
                <b-form-group label-size="sm" label="New Location">
                  <v-select
                    v-model="actionDetails.location"
                    :options="locationOptions"
                    placeholder="- Select Location -"
                    :reduce="(option) => option.value"
                    label="text"
                    size="sm"
                    clearable
                    :close-on-select="true"
                    :append-to-body="true"
                    :calculate-position="withPopper"
                  />
                </b-form-group>
              </b-col>
            </b-row>
            <b-row>
              <b-col md="6">
                <b-form-group label-size="sm" label="Asset's Condition">
                  <b-form-textarea
                    v-model="actionDetails.condition"
                    placeholder="Enter Condition Here (If Any)"
                    rows="3"
                    size="sm"
                  ></b-form-textarea>
                </b-form-group>
              </b-col>
              <b-col md="6">
                <b-form-group label-size="sm" label="Transfer Remarks">
                  <b-form-textarea
                    v-model="actionDetails.remarks"
                    placeholder="Enter Remarks Here (If Any)"
                    rows="3"
                    size="sm"
                  ></b-form-textarea>
                </b-form-group>
              </b-col>
            </b-row>
            <div class="text-right">
              <b-button
                size="sm"
                class="greyBtn mr-2"
                @click="showTransferPanel = false"
                >Cancel</b-button
              >
              <b-button
                size="sm"
                variant="primary"
                @click="confirmTransferAsset"
              >
                <font-awesome-icon icon="right-left" class="mr-1" />Confirm
                Transfer
              </b-button>
            </div>
          </b-card>
        </b-collapse>
      </b-container>
      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button size="sm" class="greyBtn mr-2" @click="closeModalView">
            Close
          </b-button>
        </div>
      </template>
    </b-modal>
    <!-- End View Details Modal -->

    <!-- ============================================================ -->
    <!-- Associated ICT Assets Modal                                  -->
    <!-- ============================================================ -->
    <b-modal
      header-class="assetColor"
      id="bv-modal-associated-ict"
      title="Associated ICT Assets"
      size="xl"
      hide-footer
    
      modal-class="aims-entry-modal"
      scrollable
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="link" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Associated ICT Assets</span>
            <span class="modal-title-desc"
              >ICT records linked to this All Asset record</span
            >
          </div>
        </div>
      </template>
      <b-container fluid>
        <div class="mb-3" v-if="assetDetails.PropertyNo">
          <strong>Asset:</strong> {{ assetDetails.PropertyNo }} —
          {{ assetDetails.Description }}
        </div>
        <b-table
          :items="associatedIctAssets"
          :fields="associatedIctFields"
          :busy.sync="isAssociatedIctBusy"
          show-empty
          small
          hover
          responsive
        >
          <template #cell(DateAcquired)="row">
            {{ formatDate(row.item.DateAcquired) }}
          </template>
          <template #cell(DateDeployed)="row">
            {{ formatDate(row.item.DateDeployed) }}
          </template>
          <template #table-busy>
            <div class="text-center text-secondary my-2">
              <b-spinner class="align-middle"></b-spinner>
              <strong>&nbsp;Loading...</strong>
            </div>
          </template>
        </b-table>
      </b-container>
    </b-modal>

    <!-- ============================================================ -->
    <!-- Add Asset Modal                                              -->
    <!-- ============================================================ -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-add-asset"
      size="lg"
      modal-class="aims-entry-modal"
      scrollable
      @close="cancelAssetDetails"
      @show="initializeAddAsset"
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="circle-plus" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Add Asset</span>
          </div>
        </div>
      </template>
      <b-container fluid class="inventory-entry-form">
        <div class="section-header">
          <span class="section-title">Classification</span>
        </div>
        <b-row>
          <b-col cols="12">
            <b-form-group label-size="sm" label="Status">
              <b-form-input
                size="sm"
                v-model="assetInfo.status"
                value="Serviceable"
                readonly
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Account *">
              <v-select
                v-model="assetInfo.assetAccount"
                :options="assetAccountOptions"
                placeholder="- Select Account -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Category">
              <v-select
                v-model="assetInfo.assetCategory"
                :options="assetCategoryOptions"
                placeholder="- Select Category -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                :disabled="!assetInfo.assetAccount"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Subcategory">
              <v-select
                v-model="assetInfo.assetSubcategory"
                :options="assetSubcategoryOptions"
                placeholder="- Select Subcategory -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                :disabled="!assetInfo.assetCategory && isEditMode"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Unit">
              <v-select
                v-model="assetInfo.unit"
                :options="unitOptions"
                placeholder="- Select Unit -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
        </b-row>

        <h5 class="inventory-entry-heading">Acquisition details</h5>
        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Department">
              <v-select
                v-model="assetInfo.assetDepartment"
                :options="departmentOptions"
                placeholder="- Select Office -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Date Acquired">
              <b-form-input
                type="date"
                v-model="assetInfo.dateAcquired"
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Item Description *">
              <b-form-textarea
                size="sm"
                v-model="assetInfo.itemDescription"
                placeholder="Enter Asset Description Here"
                rows="3"
              ></b-form-textarea>
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Cost">
              <b-input-group>
                <b-input-group-prepend>
                  <b-input-group-text>PHP</b-input-group-text>
                </b-input-group-prepend>

                <b-form-input
                  type="text"
                  v-model="assetInfo.cost"
                  placeholder="Enter Asset Cost Here"
                  @input="formatCost"
                >
                </b-form-input>
              </b-input-group>
            </b-form-group>
          </b-col>
        </b-row>

        <h5 class="inventory-entry-heading">Warranty</h5>
        <b-row class="mb-3">
          <b-col cols="12">
            <div class="d-flex align-items-center">
              
              <b-form-checkbox
                v-model="assetInfo.hasWarranty"
                name="has-warranty"
                value="true"
                unchecked-value="false"
                :disabled="!assetInfo.dateAcquired"
                class="mb-0"
              >
                Has Warranty
              </b-form-checkbox>
            </div>
          </b-col>
        </b-row>

        <!-- Warranty Period and Date Expired Fields (only show when hasWarranty is true) -->
        <b-row
          class="mb-3"
          v-if="
            (assetInfo.hasWarranty === 'true' ||
              assetInfo.hasWarranty === true) &&
            assetInfo.dateAcquired
          "
        >
          <b-col md="6">
            <b-form-group label-size="sm" label="Warranty Period (Years)">
              <b-form-input
                type="number"
                v-model.number="assetInfo.warrantyPeriod"
                placeholder="Enter warranty period in years"
                min="0"
              ></b-form-input>
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Date Expired">
              <b-form-input
                type="date"
                v-model="calculatedDateExpired"
                disabled
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row class="mb-4">
          <b-col cols="12">
            <div class="d-flex align-items-center">
              <b-form-checkbox
                v-model="assetInfo.removeAssignment"
                switch
                size="lg"
                class="mr-3"
              ></b-form-checkbox>
              <span class="font-weight-bold">Remove Asset Assignment</span>
            </div>
          </b-col>
        </b-row>

        <template v-if="!assetInfo.removeAssignment">
          <h5 class="inventory-entry-heading">Assignment details</h5>

          <b-row>
            <b-col md="6">
              <b-form-group label-size="sm" class="mb-0">
                <label class="d-flex align-items-center mb-1">
                  <small>Accountable Employee</small>
                  <b-form-checkbox
                    v-model="assetInfo.sameAsActualUser"
                    class="ml-2 mb-0"
                    size="sm"
                  >
                    Same as Actual User
                  </b-form-checkbox>
                </label>
                <b-input-group>
                  <b-form-input
                    v-model="assetInfo.accountableEmployee"
                    placeholder="Insert Accountable Employee/Officer Here . . ."
                  ></b-form-input>
                  <b-input-group-append>
                    <b-button
                      size="sm"
                      variant="primary"
                      @click="openEmployeeModal('accountable')"
                    >
                      <font-awesome-icon icon="file" />
                    </b-button>
                  </b-input-group-append>
                </b-input-group>
              </b-form-group>
            </b-col>
            <b-col md="6">
              <b-form-group label-size="sm" label="Actual User">
                <b-input-group>
                  <b-form-input
                    v-model="assetInfo.actualUser"
                    placeholder="Insert Actual User Here . . ."
                  ></b-form-input>
                  <b-input-group-append>
                    <b-button
                      size="sm"
                      variant="primary"
                      @click="openEmployeeModal('actual')"
                    >
                      <font-awesome-icon icon="file" />
                    </b-button>
                  </b-input-group-append>
                </b-input-group>
              </b-form-group>
            </b-col>
          </b-row>

          <b-row>
            <b-col md="6">
              <b-form-group label-size="sm" label="Department Assigned">
                <v-select
                  v-model="assetInfo.departmentAssigned"
                  :options="departmentOptions"
                  placeholder="- Select Office -"
                  :reduce="(option) => option.value"
                  label="text"
                  size="sm"
                  clearable
                  :close-on-select="true"
                  :append-to-body="true"
                  :calculate-position="withPopper"
                />
              </b-form-group>
            </b-col>
            <b-col md="6">
              <b-form-group label-size="sm" label="Location">
                <v-select
                  v-model="assetInfo.location"
                  :options="locationOptions"
                  placeholder="- Select Location -"
                  :reduce="(option) => option.value"
                  label="text"
                  size="sm"
                  clearable
                  :close-on-select="true"
                  :append-to-body="true"
                />
              </b-form-group>
            </b-col>
          </b-row>

          <b-row>
            <b-col md="6">
              <b-form-group label-size="sm" label="Condition">
                <b-form-textarea
                  v-model="assetInfo.condition"
                  placeholder="Enter Condition Here (If Any)"
                  rows="4"
                ></b-form-textarea>
              </b-form-group>
            </b-col>
            <b-col md="6">
              <b-form-group label-size="sm" label="Remarks">
                <b-form-textarea
                  v-model="assetInfo.remarks"
                  placeholder="Enter Remarks Here (If Any)"
                  rows="4"
                ></b-form-textarea>
              </b-form-group>
            </b-col>
          </b-row>
        </template>
      </b-container>

      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button size="sm" class="greyBtn mr-2" @click="cancelAssetDetails"
            >Cancel</b-button
          >
          <b-button size="sm" class="primaryBtn" @click="saveAssetChanges"
            >Save Asset</b-button
          >
        </div>
      </template>
    </b-modal>

    <!-- ============================================================ -->
    <!-- Edit Asset Modal                                             -->
    <!-- ============================================================ -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-edit-asset"
      size="lg"
      modal-class="aims-entry-modal"
      scrollable
      @close="cancelAssetDetails"
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="pen-to-square" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Edit Asset</span>
            
          </div>
        </div>
      </template>
      <b-container fluid class="inventory-entry-form">
        <div class="section-header">
          <i class="fas fa-chart-line"></i>
          <span class="section-title">Classification</span>
          <div class="property-no-badge">
            Property No: {{ assetInfo.PropertyNo }}
          </div>
          <b-button
            size="lg"
            variant="link"
            @click="showOtherDetailsModal"
            class="entry-other-details"
            v-b-tooltip.hover
            title="Other Details"
          >
            <font-awesome-icon icon="ellipsis" /> Other details
          </b-button>
        </div>
        <b-row>
          <b-col cols="12">
            <b-form-group label-size="sm" label="Status">
              <b-form-input
                size="sm"
                v-model="assetInfo.status"
                readonly
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Account">
              <v-select
                disabled
                v-model="assetInfo.assetAccount"
                :options="assetAccountOptions"
                placeholder="- Select Account -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Category">
              <v-select
                v-model="assetInfo.assetCategory"
                :options="assetCategoryOptions"
                placeholder="- Select Category -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Subcategory">
              <v-select
                v-model="assetInfo.assetSubcategory"
                :options="assetSubcategoryOptions"
                placeholder="- Select Subcategory -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Unit">
              <v-select
                v-model="assetInfo.unit"
                :options="unitOptions"
                placeholder="- Select Unit -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
        </b-row>

        <h5 class="inventory-entry-heading">Acquisition details</h5>
        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Department">
              <v-select
                v-model="assetInfo.assetDepartment"
                :options="departmentOptions"
                placeholder="- Select Office -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Date Acquired">
              <b-form-input
                type="date"
                v-model="assetInfo.dateAcquired"
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Item Description">
              <b-form-textarea
                size="sm"
                v-model="assetInfo.itemDescription"
                placeholder="Enter Asset Description Here"
                rows="3"
              ></b-form-textarea>
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Cost">
              <b-input-group>
                <b-input-group-prepend>
                  <b-input-group-text>PHP</b-input-group-text>
                </b-input-group-prepend>

                <b-form-input
                  type="text"
                  v-model="assetInfo.cost"
                  placeholder="Enter Asset Cost Here"
                  @input="formatCost"
                >
                </b-form-input>
              </b-input-group>
            </b-form-group>
          </b-col>
        </b-row>

        <h5 class="inventory-entry-heading">Warranty</h5>
        <b-row class="mb-3">
          <b-col cols="12">
            <div class="d-flex align-items-center">
              
              <b-form-checkbox
                v-model="assetInfo.hasWarranty"
                name="has-warranty"
                value="true"
                unchecked-value="false"
                :disabled="!assetInfo.dateAcquired"
                class="mb-0"
              >
                Has Warranty
              </b-form-checkbox>
            </div>
          </b-col>
        </b-row>

        <!-- Warranty Period and Date Expired Fields (only show when hasWarranty is true) -->
        <b-row
          class="mb-3"
          v-if="
            (assetInfo.hasWarranty === 'true' ||
              assetInfo.hasWarranty === true) &&
            assetInfo.dateAcquired
          "
        >
          <b-col md="6">
            <b-form-group label-size="sm" label="Warranty Period (Years)">
              <b-form-input
                type="number"
                v-model.number="assetInfo.warrantyPeriod"
                placeholder="Enter warranty period in years"
                min="0"
              ></b-form-input>
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Date Expired">
              <b-form-input
                type="date"
                v-model="calculatedDateExpired"
                disabled
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row class="mb-4">
          <b-col cols="12">
            <div class="d-flex align-items-center">
              <b-form-checkbox
                disabled
                v-model="assetInfo.removeAssignment"
                switch
                size="lg"
                class="mr-3"
              ></b-form-checkbox>
              <span class="font-weight-bold">Remove Asset Assignment</span>
            </div>
          </b-col>
        </b-row>

        <!-- <template v-if="!assetInfo.removeAssignment">
          <h5 class="inventory-entry-heading">Assignment details</h5>

          <b-row>
            <b-col md="6">
              <b-form-group label-size="sm" class="mb-0">
                <label class="d-flex align-items-center mb-1">
                  <small>Accountable Employee</small>
                  <b-form-checkbox
                    v-model="assetInfo.sameAsActualUser"
                    class="ml-2 mb-0"
                    size="sm"
                  >
                    Same as Actual User
                  </b-form-checkbox>
                </label>
                <b-input-group>
                  <b-form-input
                    v-model="assetInfo.accountableEmployee"
                    placeholder="Insert Accountable Employee/Officer Here . . ."
                  ></b-form-input>
                  <b-input-group-append>
                    <b-button
                      size="sm"
                      variant="primary"
                      @click="openEmployeeModal('accountable')"
                    >
                      <font-awesome-icon icon="file" />
                    </b-button>
                  </b-input-group-append>
                </b-input-group>
              </b-form-group>
            </b-col>
            <b-col md="6">
              <b-form-group label-size="sm" label="Actual User">
                <b-input-group>
                  <b-form-input
                    v-model="assetInfo.actualUser"
                    placeholder="Insert Actual User Here . . ."
                  ></b-form-input>
                  <b-input-group-append>
                    <b-button
                      size="sm"
                      variant="primary"
                      @click="openEmployeeModal('actual')"
                    >
                      <font-awesome-icon icon="file" />
                    </b-button>
                  </b-input-group-append>
                </b-input-group>
              </b-form-group>
            </b-col>
          </b-row>

          <b-row>
            <b-col md="6">
              <b-form-group label-size="sm" label="Department Assigned">
                <b-form-input
                  v-model="assetInfo.departmentAssigned"
                ></b-form-input>
              </b-form-group>
            </b-col>
            <b-col md="6">
              <b-form-group label-size="sm" label="Location">
                <v-select
                  v-model="assetInfo.location"
                  :options="locationOptions"
                  placeholder="Nothing selected"
                  :reduce="(option) => option.value"
                  label="text"
                  size="sm"
                  clearable
                  :close-on-select="true"
                  :append-to-body="true"
                  :calculate-position="withPopper"
                />
              </b-form-group>
            </b-col>
          </b-row>

          <b-row>
            <b-col md="6">
              <b-form-group label-size="sm" label="Condition">
                <b-form-textarea
                  v-model="assetInfo.condition"
                  placeholder="Enter Condition Here (If Any)"
                  rows="4"
                ></b-form-textarea>
              </b-form-group>
            </b-col>
            <b-col md="6">
              <b-form-group label-size="sm" label="Remarks">
                <b-form-textarea
                  v-model="assetInfo.remarks"
                  placeholder="Enter Remarks Here (If Any)"
                  rows="4"
                ></b-form-textarea>
              </b-form-group>
            </b-col>
          </b-row>
        </template> -->
      </b-container>

      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button size="sm" class="greyBtn mr-2" @click="cancelAssetDetails"
            >Cancel</b-button
          >
          <b-button size="sm" class="primaryBtn" :class="{ 'modal-update-btn': isEditMode }" @click="saveAssetChanges">
            {{ isEditMode ? "Update Asset" : "Save Asset" }}
          </b-button>
        </div>
      </template>
    </b-modal>
    <!-- End Edit Modal -->

    <!-- Batch Tag Generation Modal -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-batch-tags"
      size="md"
      title="Batch Tag Generation"
    
      modal-class="aims-entry-modal"
      scrollable
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="qrcode" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Generate Batch Tags</span>
            <span class="modal-title-desc"
              >Create multiple property tags at once</span
            >
          </div>
        </div>
      </template>
      <b-container fluid>
        <b-row>
          <b-col cols="12">
            <b-form-group label-size="sm" label="Select Prefix">
              <v-select
                v-model="batchGen.prefix"
                :options="batchGen.prefixOptions"
                placeholder="- Select Type -"
                :reduce="(option) => option.value"
                label="text"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Start Number">
              <b-form-input type="number" v-model.number="batchGen.start" />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="End Number">
              <b-form-input type="number" v-model.number="batchGen.end" />
            </b-form-group>
          </b-col>
        </b-row>
      </b-container>
      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button
            size="sm"
            class="greyBtn mr-2"
            @click="$bvModal.hide('bv-modal-batch-tags')"
          >
            Cancel
          </b-button>
          <b-button
            size="sm"
            class="primaryBtn"
            @click="generateBatchTags"
            :disabled="!batchGen.prefix || batchGen.start > batchGen.end"
          >
            Generate Tags
          </b-button>
        </div>
      </template>
    </b-modal>

    <!-- ============================================================ -->
    <!-- View Other Details Modal                                     -->
    <!-- ============================================================ -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-other-details"
      title="Other Details"
      size="md"
    
      modal-class="aims-entry-modal"
      scrollable
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="credit-card" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Other Asset Details</span>
            <span class="modal-title-desc"
              >View additional asset information</span
            >
          </div>
        </div>
      </template>
      <b-container fluid>
        <b-row>
          <b-col md="12">
            <b-form-group label-size="sm" label="Supplier">
              <v-select
                v-model="additionalDetails.supplier"
                :options="supplierOptions"
                placeholder="- Select Supplier -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="12">
            <b-form-group label-size="sm" label="Manufacturer">
              <v-select
                v-model="additionalDetails.manufacturer"
                :options="manufacturerOptions"
                placeholder="- Select Manufacturer -"
                :reduce="(option) => option.value"
                label="text"
                size="sm"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="12">
            <b-form-group label-size="sm" label="Asset Tag">
              <b-form-input
                size="sm"
                v-model="additionalDetails.assetTag"
                placeholder="Enter Asset Tag"
              ></b-form-input>
            </b-form-group>
          </b-col>
          <b-col md="12">
            <b-form-group label-size="sm" label="Serial Number">
              <b-form-input
                size="sm"
                v-model="additionalDetails.serialNumber"
                placeholder="Enter Serial Number"
              ></b-form-input>
            </b-form-group>
          </b-col>
          <b-col md="12">
            <b-form-group label-size="sm" label="Model">
              <b-form-input
                size="sm"
                v-model="additionalDetails.model"
                placeholder="Enter Model"
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>
      </b-container>

      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button
            size="sm"
            class="greyBtn mr-2"
            @click="closeOtherDetailsModal"
          >
            Cancel
          </b-button>
          <b-button size="sm" class="primaryBtn" :class="{ 'modal-update-btn': existingDetails && existingDetails.data && existingDetails.data.length > 0 }" @click="saveOtherDetails">
            {{
              existingDetails &&
              existingDetails.data &&
              existingDetails.data.length > 0
                ? "Update"
                : "Save Details"
            }}
          </b-button>
        </div>
      </template>
    </b-modal>

    <!-- ============================================================ -->
    <!-- Confirm Transfer Incoming Assets Modal                       -->
    <!-- ============================================================ -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-confirm-transfer-incoming"
      title="Confirm Transfer"
      size="md"
      centered
    
      modal-class="aims-entry-modal"
      scrollable
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="circle-exclamation" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Confirm Transfer</span>
            <span class="modal-title-desc"
              >Transfer selected incoming assets to All Assets</span
            >
          </div>
        </div>
      </template>

      <div class="transfer-confirm-body">
        <p class="mb-2">
          Are you sure you want to transfer
          <strong>{{ selectedItems.length }} selected incoming asset(s)</strong>
          to All Assets?
        </p>
        <b-alert variant="warning" show class="mb-2 small">
          This creates new All Asset records and removes them from the New
          Pending list.
        </b-alert>
        <ul v-if="selectedItems.length" class="transfer-confirm-list mb-0">
          <li
            v-for="item in selectedItems.slice(0, 5)"
            :key="item.IncomingAssetId"
          >
            <strong>{{ item.PrNo || item.PONo || "No PR/PO" }}</strong>
            <span class="text-muted"> — {{ item.Description }}</span>
          </li>
          <li v-if="selectedItems.length > 5" class="text-muted">
            and {{ selectedItems.length - 5 }} more...
          </li>
        </ul>
      </div>

      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button
            size="sm"
            class="greyBtn mr-2"
            @click="$bvModal.hide('bv-modal-confirm-transfer-incoming')"
          >
            Cancel
          </b-button>
          <b-button
            size="sm"
            variant="success"
            @click="confirmTransferIncoming"
          >
            <font-awesome-icon icon="arrow-right" class="mr-1" />Yes, Transfer
          </b-button>
        </div>
      </template>
    </b-modal>

    <!-- ============================================================ -->
    <!-- ICT Asset Add / Edit Modal                                   -->
    <!-- ============================================================ -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-ict-asset"
      size="lg"
      modal-class="aims-entry-modal"
      scrollable
      @close="resetIctForm"
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon
              :icon="isIctEditMode ? 'pen-to-square' : 'circle-plus'"
            />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">
              {{ isIctEditMode ? "Edit ICT Asset" : "Add ICT Asset" }}
            </span>
            
          </div>
        </div>
      </template>

      <b-container fluid class="inventory-entry-form">
        <h5 class="inventory-entry-heading">Classification and acquisition</h5>
        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Status" class="mb-2">
              <b-form-input v-model="ictInfo.status" size="sm" readonly></b-form-input>
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Qty" class="mb-2">
              <b-form-input v-model.number="ictInfo.qty" type="number" min="1" size="sm"></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Account *" class="mb-2">
              <v-select
                v-model="ictInfo.ictAccount"
                :options="assetAccountOptions"
                :reduce="(option) => option.value"
                label="text"
                placeholder="- Select Account -"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Category" class="mb-2">
              <v-select
                v-model="ictInfo.ictCategory"
                :options="assetCategoryOptions"
                :reduce="(option) => option.value"
                label="text"
                placeholder="- Select Category -"
                :disabled="!ictInfo.ictAccount"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Subcategory *" class="mb-2">
              <v-select
                v-model="ictInfo.ictSubcategory"
                :options="assetSubcategoryOptions"
                :reduce="(option) => option.value"
                label="text"
                placeholder="- Select Subcategory -"
                :disabled="!ictInfo.ictCategory"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Unit" class="mb-2">
              <v-select
                v-model="ictInfo.ictUnit"
                :options="unitOptions"
                :reduce="(option) => option.value"
                label="text"
                placeholder="- Select Unit -"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
        </b-row>

        <h5 class="inventory-entry-heading">Acquisition details</h5>
        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Asset Department" class="mb-2">
              <v-select
                v-model="ictInfo.ictDepartment"
                :options="departmentOptions"
                :reduce="(option) => option.value"
                label="text"
                placeholder="- Select Office -"
                clearable
                :close-on-select="true"
                :append-to-body="true"
                :calculate-position="withPopper"
              />
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Date Acquired" class="mb-2">
              <b-form-input
                v-model="ictInfo.dateAcquired"
                type="date"
                size="sm"
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <h5 class="inventory-entry-heading">Item identification</h5>
        <b-form-group label-size="sm" label="Item Description *" class="mb-2">
          <b-form-textarea
            v-model="ictInfo.description"
            rows="3"
            size="sm"
          ></b-form-textarea>
        </b-form-group>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Unit Cost" class="mb-2">
              <b-input-group prepend="₱">
                <b-form-input
                  v-model="ictInfo.cost"
                  type="text"
                  size="sm"
                  @input="formatIctCost"
                ></b-form-input>
              </b-input-group>
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Tag" class="mb-2">
              <b-form-input v-model="ictInfo.tag" size="sm"></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Model" class="mb-2">
              <b-form-input v-model="ictInfo.model" size="sm"></b-form-input>
            </b-form-group>
          </b-col>
          <b-col md="6">
            <b-form-group label-size="sm" label="Serial No." class="mb-2">
              <b-form-input v-model="ictInfo.serialNumber" size="sm"></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <b-row>
          <b-col md="6">
            <b-form-group label-size="sm" label="Date Deployed" class="mb-2">
              <b-form-input
                v-model="ictInfo.dateDeployed"
                type="date"
                size="sm"
              ></b-form-input>
            </b-form-group>
          </b-col>
        </b-row>

        <div class="inventory-entry-total"><span>Estimated total cost</span><strong>₱ {{ formatCurrency((Number(String(ictInfo.cost || 0).replace(/,/g, "")) || 0) * (Number(ictInfo.qty) || 0)) }}</strong></div>
        <b-form-group label-size="sm" label="Remarks" class="mb-2">
          <b-form-textarea
            v-model="ictInfo.remarks"
            rows="3"
            size="sm"
          ></b-form-textarea>
        </b-form-group>
      </b-container>

      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button
            size="sm"
            class="greyBtn mr-2"
            @click="$bvModal.hide('bv-modal-ict-asset')"
          >
            Cancel
          </b-button>
          <b-button
            size="sm"
            class="primaryBtn"
            :class="{ 'modal-update-btn': isIctEditMode }"
            :disabled="isIctSaving"
            @click="saveIctAsset"
          >
            {{
              isIctSaving
                ? "Saving..."
                : isIctEditMode
                ? "Update ICT Asset"
                : "Save ICT Asset"
            }}
          </b-button>
        </div>
      </template>
    </b-modal>

    <!-- ============================================================ -->
    <!-- Associate ICT Assets Modal                                   -->
    <!-- ============================================================ -->
    <b-modal
      no-close-on-backdrop
      header-class="assetColor"
      id="bv-modal-associate-ict"
      title="Associate ICT Asset"
      size="xl"
    
      modal-class="aims-entry-modal"
      scrollable
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon icon="link" />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">Associate ICT Assets</span>
            <span class="modal-title-desc"
              >Link ICT records to the selected All Asset record</span
            >
          </div>
        </div>
      </template>

      <b-container fluid class="ict-association-layout inventory-entry-form">
        <b-row class="ict-association-row">
          <!-- Left column: details of the All Asset being associated -->
          <b-col cols="12" lg="4" class="ict-association-left">
            <div class="ict-details-card" v-if="ictAssociationTarget">
              <div class="ict-details-header">
                <font-awesome-icon icon="circle-info" class="mr-2" />
                Asset Details
              </div>
              <dl class="ict-details-list aims-detail-grid">
                <div class="ict-details-item">
                  <dt>Property No.</dt>
                  <dd>{{ ictAssociationTarget.PropertyNo || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Description</dt>
                  <dd>{{ ictAssociationTarget.Description || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Account Title</dt>
                  <dd>{{ ictAssociationTarget.AccountTitle || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Category</dt>
                  <dd>{{ ictAssociationTarget.Category || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Subcategory</dt>
                  <dd>{{ ictAssociationTarget.Subcategory || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Status</dt>
                  <dd>{{ ictAssociationTarget.Status || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Date Acquired</dt>
                  <dd>
                    {{
                      ictAssociationTarget.DateAcquired
                        ? formatDate(ictAssociationTarget.DateAcquired)
                        : "—"
                    }}
                  </dd>
                </div>
                <div class="ict-details-item">
                  <dt>Qty</dt>
                  <dd>{{ ictAssociationTarget.Qty || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Unit Cost</dt>
                  <dd>{{ formatCurrency(ictAssociationTarget.UnitCost || 0) }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Office</dt>
                  <dd>{{ ictAssociationTarget.OfficeName || ictAssociationTarget.Office || "—" }}</dd>
                </div>
                <div class="ict-details-item">
                  <dt>Tag / Serial</dt>
                  <dd>
                    <template
                      v-if="
                        ictAssociationTarget.AssetTag ||
                        ictAssociationTarget.SerialNumber
                      "
                    >
                      {{ ictAssociationTarget.AssetTag || "—" }}
                      <span v-if="ictAssociationTarget.SerialNumber">
                        / {{ ictAssociationTarget.SerialNumber }}
                      </span>
                    </template>
                    <template v-else>—</template>
                  </dd>
                </div>
              </dl>
              <div class="ict-linked-summary">
                <font-awesome-icon icon="link" class="mr-1" />
                {{ ictAssociationInitialIds.length }} ICT asset(s) currently
                linked
              </div>
            </div>
          </b-col>

          <!-- Right column: ICT asset selection -->
          <b-col cols="12" lg="8" class="ict-association-right">
            <div
              class="d-flex justify-content-between align-items-center mb-2"
            >
              <strong>Select ICT Assets</strong>
              <b-badge variant="primary"
                >{{ selectedIctItems.length }} selected</b-badge
              >
            </div>
            <b-form-group label-size="sm" label="Search ICT Assets" class="mb-2">
              <b-form-input
                v-model="ictAssociationFilter"
                type="search"
                size="sm"
                placeholder="Search inventory..."
                debounce="500"
                @input="fetchIctAssociationItems"
              ></b-form-input>
            </b-form-group>
            <b-table
              :items="filteredIctAssociationItems"
              :fields="ictAssociationFields"
              :busy.sync="isIctAssociationBusy"
              selectable
              select-mode="multi"
              show-empty
              small
              hover
              responsive
            >
              <template #cell(selected)="row">
                <b-form-checkbox
                  v-model="row.item.selected"
                  @change="toggleIctSelection(row.item)"
                ></b-form-checkbox>
              </template>
              <template #cell(LinkedAsset)="row">
                <div
                  v-if="row.item.IsAssociated || row.item.LinkedItemHdrId"
                  class="linked-asset-cell"
                >
                  <b v-if="row.item.LinkedPropertyNo">{{
                    row.item.LinkedPropertyNo
                  }}</b>
                  <div
                    v-if="row.item.LinkedDescription"
                    class="linked-description"
                  >
                    <small>{{
                      isLinkedDescriptionExpanded(row.item.ItemIctHdrId)
                        ? row.item.LinkedDescription
                        : truncateLinkedDescription(row.item.LinkedDescription)
                    }}</small>
                    <b-button
                      v-if="isLongLinkedDescription(row.item.LinkedDescription)"
                      variant="link"
                      size="sm"
                      class="linked-toggle p-0 ml-1"
                      @click="toggleLinkedDescription(row.item.ItemIctHdrId)"
                    >
                      {{
                        isLinkedDescriptionExpanded(row.item.ItemIctHdrId)
                          ? "See less"
                          : "See more"
                      }}
                    </b-button>
                  </div>
                </div>
                <template v-else>—</template>
              </template>
              <template #table-busy>
                <div class="text-center text-secondary my-2">
                  <b-spinner class="align-middle"></b-spinner>
                  <strong>&nbsp;Loading...</strong>
                </div>
              </template>
            </b-table>
          </b-col>
        </b-row>
      </b-container>

      <template v-slot:modal-footer>
        <div class="entry-footer-actions">
          <b-button
            size="sm"
            class="greyBtn mr-2"
            @click="$bvModal.hide('bv-modal-associate-ict')"
          >
            Cancel
          </b-button>
          <b-button
            size="sm"
            class="primaryBtn"
            :disabled="ictAssociationChanges === 0 || isIctAssociationBusy"
            @click="confirmIctAssociation"
          >
            Save Associations ({{ ictAssociationChanges }})
          </b-button>
        </div>
      </template>
    </b-modal>

    <!-- ============================================================ -->
    <!-- Main Content                                                 -->
    <!-- ============================================================ -->
    <b-row>
      <b-col>
        <nav class="breadcrumb-container ml-2">
          <a href="#" class="breadcrumb-link">Home</a>
          <span class="breadcrumb-separator">▶</span>
          <span class="breadcrumb-current">Assets</span>
        </nav>
        <b-card class="cardProfile mainContent aims-assets-workspace">
          <!-- Tab Navigation -->
          <b-row class="mb-1">
            <b-col cols="12">
              <div class="asset-tabs" role="tablist" aria-label="Asset categories">
                <button
                  :class="['tab-button', { active: activeTab === 'all' }]"
                  role="tab" :aria-selected="activeTab === 'all'"
                  @click="selectTab('all')"
                >
                  <font-awesome-icon icon="boxes-stacked" class="asset-tab-icon" /> All Assets
                </button>
                <button
                  :class="[
                    'tab-button',
                    { active: activeTab === 'new-pending' },
                  ]"
                  role="tab" :aria-selected="activeTab === 'new-pending'"
                  @click="selectTab('new-pending')"
                >
                  <font-awesome-icon icon="truck-ramp-box" class="asset-tab-icon" /> Incoming Assets
                </button>
                <button
                  :class="['tab-button', { active: activeTab === 'ict' }]"
                  role="tab" :aria-selected="activeTab === 'ict'"
                  @click="selectTab('ict')"
                >
                  <font-awesome-icon icon="computer" class="asset-tab-icon" /> ICT Assets
                </button>
              </div>
            </b-col>
          </b-row>

          <div class="asset-filter-panel">
          <b-row>
            <b-col cols="12">
              <b-row class="align-items-center">
                <b-col cols="4">
                  <b-form-group label-size="sm" label="Search" class="mb-2">
                    <b-form-input
                      v-model="filter"
                      type="search"
                      id="filterEmpInput"
                      class="searchbar"
                      placeholder="Search assets..."
                      debounce="500"
                    ></b-form-input>
                  </b-form-group>
                </b-col>
                <b-col cols="2">
                  <b-form-group label-size="sm" label="Status" class="mb-2">
                    <v-select
                      class="asset-search-select"
                      :searchable="true"
                      :filter-by="filterAssetOption"
                      :reset-on-options-change="false"
                      input-id="asset-statusFilter"
                      v-model="statusFilter"
                      :options="statusOptions"
                      placeholder="Search Status..."
                      :reduce="(option) => option.value"
                      label="text"
                      
                      clearable
                      :close-on-select="true"
                      :append-to-body="true"
                      :calculate-position="withPopper"
                    />
                  </b-form-group>
                </b-col>
                <b-col cols="2">
                  <b-form-group label-size="sm" label="Account" class="mb-2">
                    <v-select
                      class="asset-search-select"
                      :searchable="true"
                      :filter-by="filterAssetOption"
                      :reset-on-options-change="false"
                      input-id="asset-accountFilter"
                      v-model="accountFilter"
                      :options="assetAccountOptions"
                      placeholder="Search Account..."
                      :reduce="(option) => option.value"
                      label="text"
                      
                      clearable
                      :close-on-select="true"
                      :append-to-body="true"
                      :calculate-position="withPopper"
                    />
                  </b-form-group>
                </b-col>
                <b-col cols="2">
                  <b-form-group label-size="sm" label="Department" class="mb-2">
                    <v-select
                      class="asset-search-select"
                      :searchable="true"
                      :filter-by="filterAssetOption"
                      :reset-on-options-change="false"
                      input-id="asset-departmentFilter"
                      v-model="departmentFilter"
                      :options="departmentOptions"
                      placeholder="Search Department..."
                      :reduce="(option) => option.value"
                      label="text"
                      
                      clearable
                      :close-on-select="true"
                      :append-to-body="true"
                      :calculate-position="withPopper"
                    />
                  </b-form-group>
                </b-col>
                <b-col
                  cols="2"
                  class="d-flex flex-column justify-content-end align-items-stretch mt-3 asset-create-buttons"
                >
                  <b-button v-if="activeTab === 'ict'" variant="dark" size="sm" class="asset-batch-button mb-2" @click="$bvModal.show('bv-modal-batch-tags')">
                    <font-awesome-icon icon="qrcode" class="mr-1" /> Generate QR Batch
                  </b-button>
                  <b-button
                    class="defaultBtn asset-add-button"
                    size="sm"
                    v-b-tooltip.hover
                    :title="
                      activeTab === 'ict'
                        ? 'Add new ICT Asset'
                        : 'Add new Asset'
                    "
                    @click="
                      activeTab === 'ict'
                        ? openIctAddModal()
                        : $bvModal.show('bv-modal-add-asset')
                    "
                  >
                    <font-awesome-icon icon="circle-plus" class="icon" />
                    {{ activeTab === "ict" ? "Add New ICT Asset" : "Add New Asset" }}
                  </b-button>
                </b-col>
              </b-row>
            </b-col>
          </b-row>

          </div>

          <b-row class="mt-2 asset-bulk-toolbar" v-if="activeTab !== 'ict'">
            <b-col
              cols="12"
              class="d-flex justify-content-between align-items-center"
            >
              <div class="d-flex align-items-center">
                <template v-if="activeTab === 'new-pending'">
                  <b-form-checkbox
                    v-model="selectAll"
                    @change="toggleSelectAll"
                    class="mr-3"
                  >
                    <small>Select All</small>
                  </b-form-checkbox>
                  <b-button
                    v-if="selectedItems.length > 0"
                    variant="success"
                    size="sm"
                    :disabled="isTransferring"
                    @click="openTransferIncomingConfirm"
                  >
                    <font-awesome-icon icon="arrow-right" class="mr-2" />
                    {{ isTransferring ? "Transferring..." : `Transfer Selected to Assets (${selectedItems.length})` }}
                  </b-button>
                </template>
                <template v-else-if="activeTab === 'all'">
                  <b-form-checkbox
                    v-model="selectAll"
                    @change="toggleSelectAll"
                    class="mr-3"
                  >
                    <small>Select All</small>
                  </b-form-checkbox>
                  <b-button
                    v-if="selectedItems.length > 0"
                    variant="primary"
                    size="sm"
                    @click="generateMultipleQRCodes"
                  >
                    <font-awesome-icon icon="qrcode" class="mr-2" />
                    Print Property QR ({{ selectedItems.length }})
                  </b-button>
                </template>
              </div>
              
            </b-col>
          </b-row>

          <div class="asset-records-heading">
            <div><h3>{{ activeTab === "ict" ? "ICT Asset Records" : activeTab === "new-pending" ? "Incoming Asset Records" : "Asset Registry" }}</h3>
              </div>
            <span class="asset-records-total">{{ totalRows }} {{ totalRows === 1 ? "record" : "records" }}</span>
          </div>
          <!-- table assets -->
          <b-overlay :show="isBusy" rounded="sm" opacity="0.88" variant="white" class="asset-table-overlay" :aria-busy="isBusy ? 'true' : 'false'">
            <template #overlay>
              <div class="asset-loading-state" role="status" aria-live="polite"><b-spinner variant="primary" label="Loading assets" /><span>Loading assets...</span></div>
            </template>
          <b-table
            id="assetTable"
            ref="assetTable"
            class="tableAsset asset-main-table" :class="{ 'asset-ict-table': activeTab === 'ict', 'asset-incoming-table': activeTab === 'new-pending' }"
            style="font-size: 14px"
            head-variant="light"
            show-empty
            stacked="sm"
            small
            no-border-collapse
            hover
            selectable
            select-mode="multi"
            :items="paginatedItems"
            :fields="tableFields"
            :sort-by.sync="sortBy"
            :sort-desc.sync="sortDesc"
            :sort-direction="sortDirection"
            
            :tbody-tr-class="getAssetRowClass"
            @row-clicked="onRowClicked"
          >
            <template v-slot:cell(selected)="row">
              <b-form-checkbox
                v-if="activeTab === 'new-pending' || row.item.PropertyNo"
                v-model="row.item.selected"
                @change="toggleSelection(row.item)"
              ></b-form-checkbox>
            </template>
            <template #empty>
              <div class="text-center text-muted py-4">
                <div v-if="!tabLoaded">Select a tab to load assets.</div>
                <div v-else>No assets found.</div>
              </div>
            </template>
            
            <template v-slot:cell(Description)="row">
              <div v-if="activeTab === 'all'" class="asset-primary d-flex align-items-center">
                <span>{{ row.item.Subcategory || row.item.Category || "—" }}</span>
                <b-button v-if="row.item.Description" v-b-tooltip.hover.focus="{ customClass: 'asset-description-tooltip', boundary: 'viewport' }" :title="row.item.Description" aria-label="View asset description" variant="link" size="sm" class="asset-description-info ml-2 p-0" @click.stop><font-awesome-icon icon="circle-info" /></b-button>
              </div>
              <div v-else class="asset-primary inventory-description">{{ row.item.Description || row.item.Subcategory || row.item.Category || "—" }}</div>
              <b-badge v-if="activeTab === 'all' && isMissingAssetSubcategory(row.item)" variant="warning">Needs Subcategory</b-badge>
              <div v-if="activeTab === 'ict' && row.item.Model" class="asset-secondary">Model: {{ row.item.Model }}</div>
            </template>
            <template v-slot:cell(Tag)="row">
              <div class="asset-identity">
                
                <div class="asset-identity-copy">
                  <div class="asset-primary">{{ row.item.Tag || "—" }}</div>
                  <div v-if="row.item.SerialNumber" class="asset-secondary">Serial: {{ row.item.SerialNumber }}</div>
                </div>
              </div>
            </template>
            <template v-slot:cell(Status)="row">
              <b-badge :variant="assetStatusVariant(row.item.Status)" class="asset-normal-status">{{ row.item.Status || "Unknown" }}</b-badge>
            </template>
            <template v-slot:cell(Category)="row">
              <div class="asset-info-block">
                <div class="asset-primary inventory-description">{{ row.item.Description || row.item.Subcategory || row.item.Category || "Unclassified" }}</div>
                <div class="inventory-classification" v-if="row.item.Category || row.item.Subcategory">{{ row.item.Category }}<span v-if="row.item.Category && row.item.Subcategory"> / </span>{{ row.item.Subcategory }}</div>
                
                
                <b-badge v-if="isMissingAssetSubcategory(row.item)" variant="warning" class="subcategory-warning-badge">Needs Subcategory</b-badge>
              </div>
            </template>
            <template v-slot:cell(AccountTitle)="row">
              <b>{{ row.item.AccountCode }}</b
              ><br />
              <small>{{ row.item.AccountTitle }}</small>
            </template>
            <template v-slot:cell(PropertyNo)="row">
              <div class="asset-identity">
                
                <div class="asset-identity-copy">
                  <div class="asset-primary">{{ isIncoming(row.item) ? (row.item.PrNo || "—") : (row.item.PropertyNo || "—") }}</div>
                  <div class="asset-secondary" v-if="isIncoming(row.item) && row.item.PONo">PO: {{ row.item.PONo }}</div>
                  <div class="asset-secondary" v-else-if="row.item.AssetTag">Tag: {{ row.item.AssetTag }}</div>
                </div>
              </div>
            </template>
            <template v-slot:cell(DateAcquired)="row">
              <div class="asset-primary">{{ formatDate(row.item.DateAcquired) }}</div>
              <div v-if="activeTab === 'ict' && row.item.DateDeployed" class="asset-secondary">Deployed: {{ formatDate(row.item.DateDeployed) }}</div>
            </template>
            <template v-slot:cell(DateDeployed)="row">
              {{ formatDate(row.item.DateDeployed) }}
            </template>
            <template v-slot:cell(UnitCost)="row">
              {{ formatCurrency(row.item.UnitCost) }}
            </template>
            <template v-slot:cell(TotalCost)="row">
              <div class="asset-primary">{{ formatCurrency(row.item.TotalCost) }}</div>
              <div v-if="activeTab === 'ict' && Number(row.item.Qty) > 1" class="asset-secondary">Qty: {{ row.item.Qty }}</div>
            </template>
            <template v-slot:cell(OfficeName)="row">
              <span>{{ row.item.OfficeName || "—" }}</span>
            </template>
            <template v-slot:cell(IsAssigned)="row">
              <span class="asset-assignment" :class="{ 'asset-assignment-active': isAssetAssigned(row.item) }">{{ isAssetAssigned(row.item) ? "Assigned" : "Unassigned" }}</span>
            </template>
            <template v-slot:cell(actions)="row">
              
              <b-dropdown class="dropdownBtn asset-row-actions" right variant="link" no-caret toggle-class="asset-action-toggle" boundary="viewport" :popper-opts="{ positionFixed: true }" @click.native.stop>
                <template #button-content>
                  <span aria-label="Actions" title="Actions" class="asset-ellipsis"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16"/></svg></span>
                </template>
                <b-dropdown-item-button v-if="activeTab === 'ict'" @click="openIctEditModal(row)">Edit ICT Asset</b-dropdown-item-button>
                <template v-else-if="isIncoming(row.item)">
                  <b-dropdown-item-button @click="encodeIncomingAsset(row.item)">
                    <font-awesome-icon
                      icon="circle-plus"
                      class="viewIcon mr-2"
                      small
                    />Encode as Asset
                  </b-dropdown-item-button>
                </template>
                <template v-else>
                  <b-dropdown-item-button @click="openEditModal(row)">
                    <font-awesome-icon
                      icon="pen-to-square"
                      class="viewIcon mr-2"
                      small
                    />View/Edit Asset
                  </b-dropdown-item-button>
                  <b-dropdown-item-button @click="viewMaintenance(row)">
                    <font-awesome-icon
                      icon="gear"
                      class="viewIcon mr-2"
                      small
                    />View Maintenance
                  </b-dropdown-item-button>
                  <b-dropdown-item-button @click="openIctAssociationModal(row)">
                    <font-awesome-icon
                      icon="link"
                      class="viewIcon mr-2"
                      small
                    />Associate ICT Asset
                  </b-dropdown-item-button>
                </template>
              </b-dropdown>
            </template>
            <template v-slot:table-caption>
              <b-row align-h="end">
                <b-col cols="6">{{ bottomLabel }}</b-col>
                <b-col cols="6">
                  <b-pagination
                    v-model="currentPage"
                    class="mr-2"
                    :total-rows="totalRows"
                    :per-page="perPage"
                    pills
                    align="right"
                    size="sm"
                  ></b-pagination>
                </b-col>
              </b-row>
            </template>
          </b-table> 
          </b-overlay>
        </b-card>
      </b-col>
    </b-row>

    <b-alert
      :show="alert.showAlert"
      dismissible
      :variant="alert.variant"
      @dismissed="alert.showAlert = null"
    >
      <font-awesome-icon
        :icon="
          alert.variant == 'success' ? 'circle-check' : 'circle-exclamation'
        "
        class="mr-1 alert-font"
      />
      {{ alert.message }}
    </b-alert>
  </div>
</template>

<script>
import axios from "axios";
import Loading from "@/components/LoadingOverlay/Loading";
import { FontAwesomeIcon } from "@fortawesome/vue-fontawesome";
import moment from "moment";
import QRCode from "qrcode";
import vSelect from "vue-select";
import { createPopper } from "@popperjs/core";

export default {
  components: {
    FontAwesomeIcon,
    vSelect,
    Loading,
  },

  data() {
    return {
      showLoading: false,
      initialLoading: true,
      assetRequestId: 0,
      currentPage: 1,
      perPage: 10,
      isBusy: false,
      isTransferring: false,
      isIctAssociationBusy: false,
      ictAssociationTarget: null,
      ictAssociationItems: [],
      selectedIctItems: [],
      ictAssociationInitialIds: [],
      ictAssociationFilter: "",
      expandedLinkedDescriptions: {},
      linkedDescriptionLimit: 60,
      sortDesc: false,
      sortDirection: "asc",
      sortBy: "PropertyNo",
      filter: "",
      statusFilter: null,
      accountFilter: null,
      departmentFilter: null,
      activeTab: "all", // Track which tab is selected: 'all' or 'new-pending'
      tabLoaded: false,
      encodedIncomingIds: [],
      encodingIncoming: null,
      selectedItems: [],
      selectAll: false,
      statusOptions: [],
      alert: {
        showAlert: 0,
        variant: "",
        message: "",
      },
      fields: [
        { key: "selected", label: "", class: "text-center", thStyle: { width: "40px" } },
        { key: "PropertyNo", label: "Property No.", sortable: true, sortDirection: "desc", class: "text-left", thStyle: { width: "23%" } },
        { key: "Category", label: "Classification", sortable: true, class: "text-left", thStyle: { width: "18%" } },
        { key: "Description", label: "Description", sortable: true, class: "text-left td-description", thStyle: { width: "27%" } },
        { key: "AccountTitle", label: "Account", sortable: true, class: "text-left", thStyle: { width: "16%" } },
        { key: "Status", label: "Status", sortable: true, sortDirection: "desc", class: "text-left", thStyle: { width: "9%" } },
        { key: "IsAssigned", label: "Assigned", class: "text-center", thStyle: { width: "78px" } },
        { key: "actions", label: "Actions", class: "text-center", thStyle: { width: "64px" } },
      ],
      assetInfo: {
        status: "Serviceable",
        assetAccount: null,
        assetCategory: null,
        assetSubcategory: null,
        assetTag: "",
        unit: null,
        assetDepartment: null,
        dateAcquired: "",
        itemDescription: "",
        cost: null,
        noWarranty: "false",
        hasWarranty: "false",
        warrantyPeriod: null,
        dateExpired: "",
        removeAssignment: false,
        accountableEmployee: "",
        accountableEmployeeID: "",
        actualUser: "",
        actualUserID: "",
        sameAsActualUser: false,
        departmentAssigned: null,
        location: null,
        condition: "",
        remarks: "",
        itemHdrId: null,
        ItemDtlId: null,
        PropertyNo: "",
      },
      assetDetails: [],
      associatedIctAssets: [],
      isAssociatedIctBusy: false,
      assetList: [],
      ictAssetList: [],
      assignmentDetails: [],
      unitOptions: [],
      employeeOptions: [],
      employeeList: [],
      isEmployeeBusy: false,
      employeeFilter: "",
      employeePerPage: 20,
      employeeCurrentPage: 1,
      lastClickedField: null,
      // Track which context the employee modal was opened from
      // 'addEdit' = from add/edit modal, 'action' = from assign/transfer panel
      employeeModalContext: "addEdit",
      employeeFields: [
        {
          key: "AccountName",
          label: "Name",
          sortable: true,
          class: "text-left",
        },
        {
          key: "EmpId",
          label: "Employee ID",
          sortable: true,
          class: "text-left",
        },
        {
          key: "DeptDesc",
          label: "Department",
          sortable: true,
          class: "text-left",
        },
      ],
      // Panels for View Details modal actions
      showUnassignPanel: false,
      showAssignPanel: false,
      showTransferPanel: false,
      // Shared action details object used by Assign / Transfer / Unassign panels
      actionDetails: {
        accountableEmployee: "",
        accountableEmployeeID: null,
        actualUser: "",
        actualUserID: null,
        sameAsActualUser: false,
        departmentAssigned: null,
        location: null,
        condition: "",
        remarks: "",
        unassignRemarks: "",
      },
      locationOptions: [],
      assetAccountOptions: [],
      assetCategoryOptions: [],
      assetSubcategoryOptions: [],
      departmentOptions: [],
      isEditMode: false,
      ictInfo: {
        status: "Serviceable",
        ictAccount: null,
        ictCategory: null,
        ictSubcategory: null,
        ictUnit: null,
        ictDepartment: null,
        dateAcquired: "",
        description: "",
        qty: 1,
        cost: null,
        remarks: "",
        tag: "",
        model: "",
        serialNumber: "",
        dateDeployed: "",
        itemIctHdrId: null,
        itemIctDtlId: null,
      },
      isIctEditMode: false,
      isIctSaving: false,
      // Additional Details Modal Data
      additionalDetails: {
        supplier: null,
        manufacturer: null,
        assetTag: "",
        serialNumber: "",
        model: "",
      },
      batchGen: {
        prefix: null,
        start: 1,
        end: 200,
        prefixOptions: [
          { text: "CPU (KC)", value: "KC" },
          { text: "MONITOR (KM)", value: "KM" },
          { text: "PRINTER (KP)", value: "KP" },
          { text: "SCANNER (KS)", value: "KS" },
          { text: "BARCODE READER (KB)", value: "KB" },
          { text: "LAPTOP (KL)", value: "KL" },
          { text: "SERVER (KSRV)", value: "KSRV" },
          { text: "SWITCH (KSW)", value: "KSW" },
          { text: "ACCESS POINT (KAP)", value: "KAP" },
        ],
      },
      existingDetails: null,
      forUpdate: null,
      supplierOptions: [],
      manufacturerOptions: [],
      // Supplier/Manufacturer filter properties
      isActive: 1,
      filter: "",
    };
  },

  async mounted() {
    this.tabLoaded = true;
    try {
      await Promise.all([
        this.getAllAssets(), this.getAccounts(), this.getStatusOptions(),
        this.getUnits(), this.getLocations(), this.getDepartments(),
        this.getSuppliers(), this.getManufacturers()
      ]);
    } finally {
      this.initialLoading = false;
    }
  },
  beforeDestroy() {
    this.assetRequestId++;
  },

  computed: {
    tableFields() {
      if (this.activeTab === "ict") return this.ictFields;
      const incoming = this.activeTab === "new-pending";
      if (!incoming) return [
        { key: "selected", label: "", thStyle: { width: "36px" } },
        { key: "PropertyNo", label: "Property No.", sortable: true, thStyle: { width: "19%" } },
        { key: "Description", label: "Classification", sortable: true },
        { key: "OfficeName", label: "Department", sortable: true, thStyle: { width: "18%" } },
        { key: "Status", label: "Status", sortable: true, thStyle: { width: "12%" } },
        { key: "IsAssigned", label: "Assignment", thStyle: { width: "12%" } },
        { key: "actions", label: "Actions", class: "text-center", thStyle: { width: "64px" } }
      ];
      return [
        { key: "selected", label: "", thStyle: { width: "36px" } },
        { key: "PropertyNo", label: incoming ? "PR / PO No." : "Property No.", sortable: true, thStyle: { width: "20%" } },
        { key: "Category", label: "Item / Classification", sortable: true },
        { key: "Status", label: "Status", sortable: true, thStyle: { width: "13%" } },
        ...(!incoming ? [{ key: "IsAssigned", label: "Assignment", thStyle: { width: "14%" } }] : []),
        { key: "actions", label: "Actions", class: "text-center", thStyle: { width: "64px" } }
      ];
    },
    ictFields() {
      return [
        { key: "Tag", label: "Asset Tag / Serial", sortable: true, thStyle: { width: "21%" } },
        { key: "Category", label: "Asset Information", sortable: true },
        { key: "DateAcquired", label: "Dates", sortable: true, thStyle: { width: "15%" } },
        { key: "TotalCost", label: "Value", sortable: true, thStyle: { width: "15%" } },
        { key: "Status", label: "Status", sortable: true, thStyle: { width: "14%" } },
        { key: "actions", label: "Actions", class: "text-center", thStyle: { width: "64px" } }
      ];
    },
    associatedIctFields() {
      return [
        { key: "Description", label: "Description", sortable: true, class: "text-left" },
        { key: "AccountTitle", label: "Account", sortable: true, class: "text-left" },
        { key: "Category", label: "Category", sortable: true, class: "text-left" },
        { key: "Subcategory", label: "Subcategory", sortable: true, class: "text-left" },
        { key: "Tag", label: "Tag", sortable: true, class: "text-left" },
        { key: "Model", label: "Model", sortable: true, class: "text-left" },
        { key: "SerialNumber", label: "Serial No.", sortable: true, class: "text-left" },
        { key: "DateAcquired", label: "Date Acquired", sortable: true, class: "text-left" },
        { key: "DateDeployed", label: "Date Deployed", sortable: true, class: "text-left" },
        { key: "Status", label: "Status", sortable: true, class: "text-left" },
      ];
    },
    filteredItems() {
      let items;

      if (this.activeTab === "ict") {
        items = [...this.ictAssetList];
      } else {
        items = this.assetList.filter(
          (item) =>
            !item.IncomingAssetId ||
            !this.encodedIncomingIds.includes(item.IncomingAssetId)
        );

        // Apply tab filter first
        if (this.activeTab === "new-pending") {
          items = items.filter(
            (item) =>
              item.Status?.toLowerCase() === "new" ||
              item.Status?.toLowerCase() === "pending"
          );
        }
      }

      // Apply search filter
      if (this.filter) {
        const searchLower = this.filter.toLowerCase();
        items = items.filter((item) => {
          return (
            item.Description?.toLowerCase().includes(searchLower) ||
            item.PropertyNo?.toString().toLowerCase().includes(searchLower) ||
            item.AccountTitle?.toLowerCase().includes(searchLower) ||
            item.OfficeName?.toLowerCase().includes(searchLower) ||
            item.Status?.toLowerCase().includes(searchLower) ||
            item.AssetTag?.toString().toLowerCase().includes(searchLower) ||
            item.Tag?.toString().toLowerCase().includes(searchLower) ||
            item.SerialNumber?.toString().toLowerCase().includes(searchLower) ||
            item.Model?.toString().toLowerCase().includes(searchLower) ||
            item.AccountCode?.toString().toLowerCase().includes(searchLower) ||
            item.Category?.toLowerCase().includes(searchLower) ||
            item.Subcategory?.toLowerCase().includes(searchLower)
          );
        });
      }

      // Apply other filters
      if (this.statusFilter) {
        items = items.filter((item) => item.Status === this.statusFilter);
      }
      if (this.accountFilter) {
        items = items.filter(
          (item) => item.AccountTitle === this.accountFilter
        );
      }
      if (this.departmentFilter && this.activeTab !== "ict") {
        items = items.filter(
          (item) => item.OfficeName === this.departmentFilter
        );
      }
      return items;
    },
    ictAssociationFields() {
      return [
        { key: "selected", label: "", thStyle: { width: "5%" } },
        { key: "Description", label: "Description", sortable: true },
        { key: "AccountTitle", label: "Account", sortable: true },
        { key: "Category", label: "Category", sortable: true },
        { key: "Tag", label: "Tag", sortable: true },
        { key: "SerialNumber", label: "Serial No.", sortable: true },
        { key: "LinkedAsset", label: "Currently Linked To", sortable: true },
      ];
    },
    ictAssociationChanges() {
      const current = new Set(this.selectedIctItems.map((item) => item.ItemIctHdrId));
      const initial = new Set(this.ictAssociationInitialIds);
      let changes = 0;
      current.forEach((id) => { if (!initial.has(id)) changes += 1; });
      initial.forEach((id) => { if (!current.has(id)) changes += 1; });
      return changes;
    },
    filteredIctAssociationItems() {
      const text = String(this.ictAssociationFilter || "").toLowerCase().trim();
      if (!text) return this.ictAssociationItems;
      return this.ictAssociationItems.filter((item) =>
        [item.Description, item.AccountTitle, item.Category, item.Tag, item.SerialNumber,
         item.LinkedPropertyNo, item.LinkedDescription]
          .some((value) => String(value || "").toLowerCase().includes(text))
      );
    },
    paginatedItems() {
      const start = (this.currentPage - 1) * this.perPage;
      return this.filteredItems.slice(start, start + this.perPage);
    },
    totalRows() {
      return this.filteredItems.length;
    },
    bottomLabel() {
      let end = this.perPage * this.currentPage;
      let start = end - this.perPage + 1;
      if (end > this.filteredItems.length) end = this.filteredItems.length;
      if (this.filteredItems.length === 0) start = 0;
      return `Showing ${start} to ${end} of ${this.filteredItems.length} entries`;
    },
    filteredEmployees() {
      if (!this.employeeFilter) return this.employeeList;
      const f = this.employeeFilter.toLowerCase();
      return this.employeeList.filter(
        (emp) =>
          (emp.AccountName && emp.AccountName.toLowerCase().includes(f)) ||
          (emp.EmpId && emp.EmpId.toString().toLowerCase().includes(f)) ||
          (emp.DeptDesc && emp.DeptDesc.toLowerCase().includes(f)) ||
          (emp.Position && emp.Position.toLowerCase().includes(f)) ||
          (emp.Email && emp.Email.toLowerCase().includes(f))
      );
    },
    // paginatedEmployees() {
    //   const start = (this.employeeCurrentPage - 1) * this.employeePerPage;
    //   return this.filteredEmployees.slice(start, start + this.employeePerPage);
    // },
    accountableEmployeeDisplay: {
      get() {
        return this.assetInfo.accountableEmployee || "";
      },
      set(value) {
        this.assetInfo.accountableEmployee = value;
      },
    },
    actualUserDisplay: {
      get() {
        return this.assetInfo.actualUser || "";
      },
      set(value) {
        this.assetInfo.actualUser = value;
      },
    },
    calculatedDateExpired: {
      get() {
        if (
          !this.assetInfo.dateAcquired ||
          !this.assetInfo.warrantyPeriod ||
          this.assetInfo.warrantyPeriod <= 0
        ) {
          return "";
        }

        const acquiredDate = new Date(this.assetInfo.dateAcquired);
        const expiredDate = new Date(
          acquiredDate.getFullYear() + this.assetInfo.warrantyPeriod,
          acquiredDate.getMonth(),
          acquiredDate.getDate()
        );

        // Format as YYYY-MM-DD for input[type="date"]
        const year = expiredDate.getFullYear();
        const month = String(expiredDate.getMonth() + 1).padStart(2, "0");
        const day = String(expiredDate.getDate()).padStart(2, "0");
        return `${year}-${month}-${day}`;
      },
      set(value) {
        this.assetInfo.dateExpired = value;
      },
    },
  },

  watch: {
    filter: {
      handler() {
        if (this.tabLoaded) this.getAllAssets();
      },
    },
    activeTab() {
      this.currentPage = 1;
      this.selectedItems = [];
      this.selectAll = false;
      this.sortBy = this.activeTab === "ict" ? "Description" : "PropertyNo";
    },
    statusFilter() {
      this.currentPage = 1;
    },
    accountFilter() {
      this.currentPage = 1;
      if (this.tabLoaded) this.getAllAssets();
    },
    departmentFilter() {
      this.currentPage = 1;
    },
    employeeFilter: {
      handler() {
        if (this.employeeList.length > 0 || this.employeeFilter === "") {
          this.getEmployees();
        }
      },
      immediate: false,
    },
    "assetInfo.assetAccount": {
      handler(newValue, oldValue) {
        // Clear dependent fields when account changes
        this.assetInfo.assetCategory = null;
        this.assetInfo.assetSubcategory = null;
        this.assetCategoryOptions = [];
        this.assetSubcategoryOptions = [];
        // Load categories for new account if account is selected
        if (newValue) {
          this.getCategories();
        }
      },
      deep: true,
    },
    "assetInfo.assetCategory": {
      handler(newValue, oldValue) {
        // Clear dependent field when category changes
        this.assetInfo.assetSubcategory = null;
        this.assetSubcategoryOptions = [];
        // Load subcategories for new category if category is selected
        if (newValue) {
          this.getSubcategories();
        }
      },
      deep: true,
    },
    "ictInfo.ictAccount"(newValue) {
      this.ictInfo.ictCategory = null;
      this.ictInfo.ictSubcategory = null;
      this.assetCategoryOptions = [];
      this.assetSubcategoryOptions = [];
      if (newValue) {
        this.getCategories(newValue);
      }
    },
    "ictInfo.ictCategory"(newValue) {
      this.ictInfo.ictSubcategory = null;
      this.assetSubcategoryOptions = [];
      if (newValue) {
        this.getSubcategories(newValue, this.isIctEditMode);
      }
    },
    "assetInfo.sameAsActualUser"(newValue) {
      if (newValue) {
        this.assetInfo.actualUser = this.assetInfo.accountableEmployee;
        this.assetInfo.actualUserID = this.assetInfo.accountableEmployeeID;
      } else {
        this.assetInfo.actualUser = "";
        this.assetInfo.actualUserID = null;
      }
    },
    "actionDetails.sameAsActualUser"(newValue) {
      if (newValue) {
        this.actionDetails.actualUser = this.actionDetails.accountableEmployee;
        this.actionDetails.actualUserID =
          this.actionDetails.accountableEmployeeID;
      } else {
        this.actionDetails.actualUser = "";
        this.actionDetails.actualUserID = null;
      }
    },
    "assetInfo.assetSubcategory"(newValue) {
      if (newValue) {
        // this.generateAssetTag();
      }
    },
  },

  methods: {
    isAssetAssigned(item) { return item.IsAssigned === true || item.IsAssigned === 1 || item.IsAssigned === "1" || String(item.IsAssigned).toLowerCase() === "true"; },
    filterAssetOption(option, label, search) {
      const query = String(search || "").trim().toLowerCase();
      const haystack = [label, option && option.text, option && option.value, option && option.AccountCode, option && option.AccountTitle, option && option.OfficeName].filter(v => v != null).join(" ").toLowerCase();
      return query.split(/\s+/).every(term => haystack.includes(term));
    },
    assetStatusVariant(status) {
      const value = String(status || "").trim().toLowerCase();
      if (value === "serviceable") return "success";
      if (value === "unserviceable") return "danger";
      if (value === "pending" || value === "for repair") return "warning";
      if (value === "new") return "primary";
      return "secondary";
    },
    // generateAssetTag() {
    //   const subcategoryPrefixMap = {
    //     CPU: "KC",
    //     MONITOR: "KM",
    //     PRINTER: "KP",
    //     SCANNER: "KS",
    //     "BARCODE READER": "KB",
    //     LAPTOP: "KL",
    //     SERVER: "KSRV",
    //     SWITCH: "KSW",
    //     "ACCESS POINT": "KAP",
    //   };

    //   // Get the subcategory text from the selected option
    //   const subcategoryText =
    //     typeof this.assetInfo.assetSubcategory === "object"
    //       ? this.assetInfo.assetSubcategory.text
    //       : this.getSubcategoryText(this.assetInfo.assetSubcategory);

    //   const prefix = subcategoryPrefixMap[subcategoryText?.toUpperCase()];

    //   if (prefix) {
    //     // Auto-generate tag with prefix and sequential number
    //     const nextNumber = this.getNextAssetNumber(prefix);
    //     this.assetInfo.assetTag = `${prefix}-${nextNumber
    //       .toString()
    //       .padStart(4, "0")}`;
    //   }
    //   // If no prefix match, leave assetTag empty for manual entry
    // },

    getSubcategoryText(subcategoryId) {
      const subcategory = this.assetSubcategoryOptions.find(
        (option) => option.value === subcategoryId
      );
      return subcategory ? subcategory.text : "";
    },

    getNextAssetNumber(prefix) {
      // This would ideally come from an API call to get the next sequence
      // For now, we'll use a simple increment based on existing assets
      const existingAssets = this.assetList.filter(
        (asset) => asset.AssetTag && asset.AssetTag.startsWith(prefix)
      );

      if (existingAssets.length === 0) {
        return 1;
      }

      // Extract numbers from existing tags and find the highest
      const numbers = existingAssets.map((asset) => {
        const match = asset.AssetTag.match(new RegExp(`${prefix}-(\\d+)`));
        return match ? parseInt(match[1]) : 0;
      });

      return Math.max(...numbers) + 1;
    },

    withPopper(dropdownList, component, { width }) {
      dropdownList.style.width = width;
      const popper = createPopper(component.$refs.toggle, dropdownList, {
        placement: "bottom-start",
        modifiers: [
          { name: "offset", options: { offset: [0, 2] } },
          {
            name: "toggleClass",
            enabled: true,
            phase: "write",
            fn({ state }) {
              component.$el.classList.toggle(
                "drop-up",
                state.placement === "top"
              );
            },
          },
        ],
      });
      return () => popper.destroy();
    },

    formatCurrency(value) {
      return new Intl.NumberFormat("en-PH", {
        style: "decimal",
        minimumFractionDigits: 2,
        maximumFractionDigits: 2,
      }).format(value);
    },
    formatCost(value) {
      // Remove non-numeric characters except decimal point
      let cleanValue = value.replace(/[^0-9.]/g, "");

      // Remove multiple decimal points
      const parts = cleanValue.split(".");
      if (parts.length > 2) {
        cleanValue = parts[0] + "." + parts.slice(1).join("");
      }

      // Format as currency
      if (cleanValue) {
        const numValue = parseFloat(cleanValue);
        if (!isNaN(numValue)) {
          this.assetInfo.cost = new Intl.NumberFormat("en-PH", {
            style: "decimal",
            minimumFractionDigits: 0,
            maximumFractionDigits: 2,
          }).format(numValue);
        }
      } else {
        this.assetInfo.cost = "";
      }
    },
    showAlert(message, variant) {
      this.alert = { showAlert: 3, variant, message };
    },

    // ── API calls ──────────────────────────────────────────────────────────
    async getAccounts() {
      try {
        const res = await this.$axios.get(
          `${this.$axios.defaults.baseURL}/file-maintenance/accounts/get-all-GenBOS`
        );
        this.assetAccountOptions = res.data
          .map((a) => ({ value: a.value, text: a.text }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load accounts", error);
      }
    },
    async getCategories(accountId = null) {
      const targetAccountId = accountId || this.assetInfo.assetAccount;
      if (!targetAccountId) {
        this.assetCategoryOptions = [];
        return;
      }
      try {
        const res = await this.$axios.get(
          `${this.$axios.defaults.baseURL}/admin/SMS/get-account-category?RefAccountId=${targetAccountId}`
        );
        this.assetCategoryOptions = res.data
          .map((c) => ({
            value: c.account_category_id,
            text: c.account_category_description,
          }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load categories", error);
      }
    },
    async getSubcategories(categoryId = null, isEdit = this.isEditMode) {
      const targetCategoryId =
        categoryId ||
        this.assetInfo.assetCategory?.value ||
        this.assetInfo.assetCategory;
      if (!targetCategoryId) {
        this.assetSubcategoryOptions = [];
        return;
      }
      try {
        let url;
        if (!isEdit) {
          // When adding a new asset, use the get-asset endpoint
          url = `${this.$axios.defaults.baseURL}/file-maintenance/subcategory/get-asset?SubcategoryId=0`;
        } else {
          // When editing, use the existing endpoint
          url = `${this.$axios.defaults.baseURL}/file-maintenance/subcategory/get-all-by-category-id/?RefCategoryId=${targetCategoryId}`;
        }
        const res = await this.$axios.get(url);
        this.assetSubcategoryOptions = res.data
          .map((s) => ({ value: s.subcategory_id, text: s.subcategory_desc }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load subcategories", error);
      }
    },
    async getSuppliers() {
      try {
        const res = await this.$axios.get(
          `${
            this.$axios.defaults.baseURL
          }/file-maintenance/suppliers/get-all/?isActive=${
            this.isActive
          }&supplier=${this.filter || ""}`
        );
        this.supplierOptions = res.data
          .map((s) => ({ value: s.supplier_id, text: s.supplier_name }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load suppliers", error);
        this.alert = {
          showAlert: true,
          variant: "danger",
          message: "Failed to load suppliers data",
        };
      }
    },
    async getManufacturers() {
      try {
        const res = await this.$axios.get(
          `${
            this.$axios.defaults.baseURL
          }/file-maintenance/manufacturers/get-all?manufacturer=${
            this.filter || ""
          }&isActive=${this.isActive}`
        );
        this.manufacturerOptions = res.data
          .map((m) => ({ value: m.manufacturer_id, text: m.manufacturer_name }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load manufacturers", error);
        this.alert = {
          showAlert: true,
          variant: "danger",
          message: "Failed to load manufacturers data",
        };
      }
    },
    async getStatusOptions() {
      try {
        const res = await this.$axios.get(
          `${this.$axios.defaults.baseURL}/file-maintenance/status/get-all`
        );
        this.statusOptions = res.data
          .map((s) => ({ value: s.status, text: s.status }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load status options", error);
      }
    },
    async getUnits() {
      try {
        const res = await this.$axios.get(
          `${this.$axios.defaults.baseURL}/file-maintenance/units/get-all`
        );
        this.unitOptions = res.data
          .map((u) => ({ value: u.unit_id, text: u.unit_description }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load unit options", error);
      }
    },
    async getLocations() {
      try {
        const res = await this.$axios.get(
          `${this.$axios.defaults.baseURL}/admin/locations/get-all`
        );
        this.locationOptions = res.data
          .map((l) => ({ value: l.location_id, text: l.location }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load location options", error);
      }
    },
    async getDepartments() {
      try {
        const res = await this.$axios.get(
          `${this.$axios.defaults.baseURL}/admin/BOS/get-func-offices`
        );
        this.departmentOptions = res.data
          .map((o) => ({
            value: o.FuncPerOfficeId || o.Func_per_Office_ID,
            text: o.FuncOffice,
          }))
          .sort((a, b) => a.text.localeCompare(b.text));
      } catch (error) {
        console.error("Failed to load department filter options", error);
      }
    },
    async getEmployees() {
      this.isEmployeeBusy = true;
      try {
        const res = await this.$axios.get(
          `${
            this.$axios.defaults.baseURL
          }/admin/HRMS/get-employees?IsAssigned=1&IsAll=0&text=${
            this.employeeFilter || ""
          }`
        );
        this.employeeList = res.data;
        this.$bvModal.show("bv-modal-employee-selection");
      } catch (error) {
        console.error("Failed to load employee options", error);
        this.showAlert("Failed to load employees", "danger");
      } finally {
        this.isEmployeeBusy = false;
      }
    },
    isIncoming(item) {
      return !!item && (!!item.IncomingAssetId || this.activeTab === "new-pending");
    },
    isIctAsset(item) {
      if (!item) return false;
      const normalize = (value) =>
        String(value || "").toLowerCase().replace(/\s+/g, " ").trim();
      const account = normalize(item.AccountTitle);
      const category = normalize(item.Category);
      const subcategory = normalize(item.Subcategory);
      return (
        account.includes("information and communication technology") ||
        category.includes("ict") ||
        subcategory.includes("ict")
      );
    },
    isMissingAssetSubcategory(item) {
      if (this.activeTab !== "all" || !item) return false;

      const subcategoryId = Number(item.SubcategoryId);
      const hasSubcategoryId =
        Number.isFinite(subcategoryId) && subcategoryId > 0;
      const hasSubcategoryLabel = String(item.Subcategory || "").trim() !== "";

      return !hasSubcategoryId || !hasSubcategoryLabel;
    },
    getAssetRowClass(item, type) {
      if (type !== "row") return "";
      return this.isMissingAssetSubcategory(item)
        ? "row-needs-subcategory"
        : "";
    },
    async selectTab(tab) {
      if (this.activeTab === tab && this.tabLoaded) return;
      this.activeTab = tab;
      this.tabLoaded = true;
      await this.getAllAssets();
    },
    async getAllAssets() {
      const requestId = ++this.assetRequestId;
      const tab = this.activeTab;
      this.isBusy = true;
      this.showLoading = true;
      try {
        const base = this.$axios.defaults.baseURL;
        let url;
        if (tab === "ict") {
          url = `${base}/items/get-ict-assets?text=${encodeURIComponent(
            this.filter || ""
          )}`;
        } else if (tab === "new-pending") {
          url = `${base}/items/get-incoming-assets?text=${encodeURIComponent(
            this.filter || ""
          )}`;
        } else {
          url = `${base}/items/get-filter?text=${encodeURIComponent(
            this.filter || ""
          )}`;
          if (this.accountFilter) url += `&accountTitle=${this.accountFilter}`;
        }
        const res = await this.$axios.get(url);
        if (requestId !== this.assetRequestId) return;
        this.currentPage = 1;
        if (tab === "ict") {
          this.ictAssetList = res.data || [];
        } else {
          this.assetList = res.data || [];
        }
      } catch (error) {
        if (requestId !== this.assetRequestId) return;
        console.error("Failed to load Assets", error);
        this.showAlert("Failed to load Assets", "danger");
      } finally {
        if (requestId === this.assetRequestId) {
          this.isBusy = false;
          this.showLoading = false;
        }
      }
    },

    // ── ICT asset add / edit ───────────────────────────────────────────────
    resetIctForm() {
      this.ictInfo = {
        status: "Serviceable",
        ictAccount: null,
        ictCategory: null,
        ictSubcategory: null,
        ictUnit: null,
        ictDepartment: null,
        dateAcquired: "",
        description: "",
        qty: 1,
        cost: null,
        remarks: "",
        tag: "",
        model: "",
        serialNumber: "",
        dateDeployed: "",
        itemIctHdrId: null,
        itemIctDtlId: null,
      };
      this.isIctEditMode = false;
    },
    formatIctCost(value) {
      let cleanValue = String(value || "").replace(/[^0-9.]/g, "");
      const parts = cleanValue.split(".");
      if (parts.length > 2) {
        cleanValue = parts[0] + "." + parts.slice(1).join("");
      }
      if (cleanValue) {
        const numValue = parseFloat(cleanValue);
        if (!isNaN(numValue)) {
          this.ictInfo.cost = new Intl.NumberFormat("en-PH", {
            style: "decimal",
            minimumFractionDigits: 0,
            maximumFractionDigits: 2,
          }).format(numValue);
        }
      } else {
        this.ictInfo.cost = "";
      }
    },
    async openIctAddModal() {
      this.resetIctForm();
      this.isIctSaving = false;
      await this.getSubcategories(null, false);
      this.$bvModal.show("bv-modal-ict-asset");
    },
    async openIctEditModal(row) {
      const item = row.item;
      if (!item || !item.ItemIctHdrId) return;

      this.resetIctForm();
      this.isIctEditMode = true;
      this.ictInfo = {
        ...this.ictInfo,
        status: this.getStatusText(item.StatusId),
        ictAccount: item.RefAccountId || null,
        ictUnit: item.RefUnitId || null,
        ictDepartment: item.FuncPerOfficeId || null,
        dateAcquired: item.DateAcquired
          ? String(item.DateAcquired).split("T")[0]
          : "",
        description: item.Description || "",
        qty: item.Qty || 1,
        cost: this.formatCurrency(item.UnitCost),
        remarks: item.Remarks || "",
        tag: item.Tag || "",
        model: item.Model || "",
        serialNumber: item.SerialNumber || "",
        dateDeployed: item.DateDeployed
          ? String(item.DateDeployed).split("T")[0]
          : "",
        itemIctHdrId: item.ItemIctHdrId,
        itemIctDtlId: item.ItemIctDtlId || null,
      };

      await this.getCategories(item.RefAccountId);
      const categoryOption = this.assetCategoryOptions.find(
        (option) => option.value === item.RefCategoryId
      );
      this.ictInfo.ictCategory = categoryOption ? categoryOption.value : null;

      await this.getSubcategories(item.RefCategoryId || null, true);
      const subcategoryOption = this.assetSubcategoryOptions.find(
        (option) => option.value === item.SubcategoryId
      );
      this.ictInfo.ictSubcategory = subcategoryOption
        ? subcategoryOption.value
        : null;

      this.$bvModal.show("bv-modal-ict-asset");
    },
    async saveIctAsset() {
      if (!String(this.ictInfo.description || "").trim()) {
        this.showAlert("Description is required.", "warning");
        return;
      }
      if (!this.ictInfo.ictAccount || !this.ictInfo.ictSubcategory) {
        this.showAlert("Account and Subcategory are required.", "warning");
        return;
      }

      if (!Number.isInteger(Number(this.ictInfo.qty)) || Number(this.ictInfo.qty) < 1) {
        this.showAlert("Quantity must be a positive whole number.", "warning");
        return;
      }
      this.isIctSaving = true;
      try {
        const payload = {
          RefAccountId: this.ictInfo.ictAccount,
          RefCategoryId:
            this.ictInfo.ictCategory?.value || this.ictInfo.ictCategory || null,
          SubcategoryId:
            this.ictInfo.ictSubcategory?.value || this.ictInfo.ictSubcategory,
          FuncPerOfficeId: this.ictInfo.ictDepartment || null,
          DateAcquired: this.ictInfo.dateAcquired || null,
          Description: this.ictInfo.description,
          Qty: this.ictInfo.qty || 1,
          UnitId: this.ictInfo.ictUnit || null,
          UnitCost: this.ictInfo.cost || 0,
          StatusId: this.getStatusId(this.ictInfo.status),
          Remarks: this.ictInfo.remarks || null,
          Tag: this.ictInfo.tag || null,
          Model: this.ictInfo.model || null,
          SerialNumber: this.ictInfo.serialNumber || null,
          DateDeployed: this.ictInfo.dateDeployed || null,
          ItemIctDtlId: this.ictInfo.itemIctDtlId || null,
          CreatedBy: localStorage.id,
          UpdatedBy: localStorage.id,
        };

        const base = this.$axios.defaults.baseURL;
        if (this.isIctEditMode) {
          await this.$axios.put(
            `${base}/items/update-ict-asset/${this.ictInfo.itemIctHdrId}`,
            payload
          );
          this.showAlert("ICT asset updated successfully!", "success");
        } else {
          await this.$axios.post(`${base}/items/insert-ict-asset`, payload);
          this.showAlert("ICT asset saved successfully!", "success");
        }

        this.$bvModal.hide("bv-modal-ict-asset");
        this.resetIctForm();
        await this.getAllAssets();
      } catch (error) {
        console.error("Failed to save ICT asset", error);
        this.showAlert(
          error.response?.data?.error || "Failed to save ICT asset",
          "danger"
        );
      } finally {
        this.isIctSaving = false;
      }
    },

    // ── ICT association ────────────────────────────────────────────────────
    async openIctAssociationModal(row) {
      this.ictAssociationTarget = row.item;
      this.ictAssociationFilter = "";
      this.selectedIctItems = [];
      this.ictAssociationInitialIds = [];
      this.expandedLinkedDescriptions = {};
      await this.fetchIctAssociationItems();
      this.$bvModal.show("bv-modal-associate-ict");
    },
    async fetchIctAssociationItems() {
      if (!this.ictAssociationTarget) return;
      this.isIctAssociationBusy = true;
      try {
        const base = this.$axios.defaults.baseURL;
        const res = await this.$axios.get(
          `${base}/items/get-ict-assets-for-association?ItemHdrId=${this.ictAssociationTarget.ItemHdrId}&text=${encodeURIComponent(
            this.ictAssociationFilter || ""
          )}`
        );
        const targetItemHdrId = Number(this.ictAssociationTarget.ItemHdrId);
        this.ictAssociationItems = (res.data || [])
          .filter((item) => {
            const linkedItemHdrId = Number(item.LinkedItemHdrId);
            return !linkedItemHdrId || linkedItemHdrId === targetItemHdrId;
          })
          .map((item) => ({
            ...item,
            selected: !!item.IsAssociated,
          }));
        this.ictAssociationInitialIds = this.ictAssociationItems
          .filter((item) => item.IsAssociated)
          .map((item) => item.ItemIctHdrId);
        this.selectedIctItems = this.ictAssociationItems.filter(
          (item) => item.selected
        );
      } catch (error) {
        console.error("Failed to load ICT assets", error);
        this.showAlert("Failed to load ICT assets", "danger");
      } finally {
        this.isIctAssociationBusy = false;
      }
    },
    toggleIctSelection(item) {
      if (item.selected) {
        if (!this.selectedIctItems.find((s) => s.ItemIctHdrId === item.ItemIctHdrId)) {
          this.selectedIctItems.push(item);
        }
      } else {
        this.selectedIctItems = this.selectedIctItems.filter(
          (s) => s.ItemIctHdrId !== item.ItemIctHdrId
        );
      }
    },
    async confirmIctAssociation() {
      if (!this.ictAssociationTarget || !this.ictAssociationTarget.ItemHdrId) {
        this.showAlert("No All Asset record selected.", "warning");
        return;
      }
      if (this.ictAssociationChanges === 0) {
        this.showAlert("No association changes to save.", "warning");
        return;
      }

      const current = new Set(
        this.selectedIctItems.map((item) => item.ItemIctHdrId)
      );
      const initial = new Set(this.ictAssociationInitialIds);
      const toAssociate = [...current].filter((id) => !initial.has(id));
      const toUnassociate = [...initial].filter((id) => !current.has(id));

      this.isIctAssociationBusy = true;
      try {
        const base = this.$axios.defaults.baseURL;
        const payload = {
          item_hdr_id: this.ictAssociationTarget.ItemHdrId,
          UpdatedBy: localStorage.id,
        };
        let associatedCount = 0;
        let unassociatedCount = 0;

        if (toAssociate.length > 0) {
          const res = await this.$axios.post(
            `${base}/items/associate-ict-assets`,
            { ...payload, itemIctHdrIds: toAssociate }
          );
          associatedCount = res.data?.associatedCount || toAssociate.length;
        }
        if (toUnassociate.length > 0) {
          const res = await this.$axios.post(
            `${base}/items/unassociate-ict-assets`,
            { ...payload, itemIctHdrIds: toUnassociate }
          );
          unassociatedCount = res.data?.unassociatedCount || toUnassociate.length;
        }

        this.showAlert(
          `${associatedCount} ICT asset(s) associated, ${unassociatedCount} unassociated.`,
          "success"
        );
        this.$bvModal.hide("bv-modal-associate-ict");
        this.selectedIctItems = [];
        this.ictAssociationInitialIds = [];
        this.ictAssociationTarget = null;
        await this.getAllAssets();
      } catch (error) {
        console.error("Failed to save ICT asset associations", error);
        this.showAlert(
          error.response?.data?.error || "Failed to save ICT asset associations",
          "danger"
        );
      } finally {
        this.isIctAssociationBusy = false;
      }
    },

    // ── Currently Linked To text toggle ───────────────────────────────────
    isLinkedDescriptionExpanded(id) {
      return !!this.expandedLinkedDescriptions[id];
    },
    toggleLinkedDescription(id) {
      this.$set(
        this.expandedLinkedDescriptions,
        id,
        !this.expandedLinkedDescriptions[id]
      );
    },
    isLongLinkedDescription(text) {
      return String(text || "").length > this.linkedDescriptionLimit;
    },
    truncateLinkedDescription(text) {
      const value = String(text || "");
      if (value.length <= this.linkedDescriptionLimit) return value;
      return `${value.slice(0, this.linkedDescriptionLimit).trimEnd()}…`;
    },

    // ── Row / Modal actions ────────────────────────────────────────────────
    formatDate(value) {
      if (!value) return "";
      return moment(value).isValid() ? moment(value).format("YYYY - MMMM D") : "";
    },
    async fetchAssociatedIctAssets(itemHdrId) {
      this.associatedIctAssets = [];
      if (!itemHdrId) return;
      this.isAssociatedIctBusy = true;
      try {
        const res = await this.$axios.get(
          `${
            this.$axios.defaults.baseURL
          }/items/get-ict-assets?ItemHdrId=${itemHdrId}&text=`
        );
        this.associatedIctAssets = res.data || [];
      } catch (error) {
        console.error("Failed to load associated ICT assets", error);
      } finally {
        this.isAssociatedIctBusy = false;
      }
    },
    openAssociatedIctModal() {
      this.$bvModal.show("bv-modal-associated-ict");
    },
    async onRowClicked(item) {
      if (this.activeTab === "ict") return;
      if (this.isIncoming(item)) return;
      if (item) {
        try {
          // Fetch detailed item data
          const res = await this.$axios.get(
            `${this.$axios.defaults.baseURL}/items/get-one?ItemHdrId=${item.ItemHdrId}`
          );
          this.assetDetails = res.data;
          console.log("Fetched asset details:", this.assetDetails);

          await this.fetchAssociatedIctAssets(item.ItemHdrId);

          // Reset all panels
          this.showUnassignPanel = false;
          this.showAssignPanel = false;
          this.showTransferPanel = false;
          this.resetActionDetails();
          this.$bvModal.show("bv-modal-asset-details");
        } catch (error) {
          console.error("Failed to fetch asset details", error);
          this.showAlert("Failed to load asset details", "danger");
        }
      }
    },

    async encodeIncomingAsset(item) {
      this.resetAssetForm();
      this.isEditMode = false;
      this.encodingIncoming = item || null;

      const matchedUnit = this.unitOptions.find(
        (option) =>
          String(option.text).toLowerCase() === String(item.Unit || "").toLowerCase()
      );

      this.assetInfo = {
        ...this.assetInfo,
        assetAccount: item.RefAccountId || null,
        assetDepartment: item.FuncPerOfficeId
          ? String(item.FuncPerOfficeId)
          : null,
        itemDescription: item.Description || "",
        cost: item.UnitCost !== null && item.UnitCost !== undefined
          ? this.formatCurrency(item.UnitCost)
          : null,
        unit: matchedUnit ? matchedUnit.value : null,
        remarks: `PR: ${item.PrNo || ""}${item.PONo ? ` | PO: ${item.PONo}` : ""}`,
      };

      await this.getCategories();
      this.assetInfo.assetCategory =
        this.assetCategoryOptions.find(
          (option) => option.text === item.Category
        ) || null;
      await this.getSubcategories(this.assetInfo.assetCategory?.value || null);

      this.$bvModal.show("bv-modal-add-asset");
    },

    // ── FIX: Load categories then subcategories sequentially ──────────────
    async openEditModal(row) {
      if (!row.item.ItemHdrId) {
        this.showAlert("This incoming asset has no encoded record yet.", "warning");
        return;
      }
      this.isEditMode = true;
      console.log(row);

      this.assetInfo = {
        ...this.assetInfo,
        itemId: row.item.ItemHdrId,
        itemHdrId: row.item.ItemHdrId,
        assetAccount: row.item.RefAccountId,
        assetCategory: null,
        assetSubcategory: null,
        unit: row.item.UnitId,
        assetDepartment: String(row.item.FuncPerOfficeId),
        dateAcquired: row.item.DateAcquired
          ? row.item.DateAcquired.split("T")[0]
          : "",
        itemDescription: row.item.Description || "",
        cost: this.formatCurrency(row.item.UnitCost),
        status: this.getStatusText(row.item.StatusId),
        assetTag: row.item.AssetTag || "",
        remarks: row.item.Remarks || "",
        accountableEmployee: row.item.EmployeeAssigned || "",
        actualUser: row.item.EmployeeUser || "",
        departmentAssigned: row.item.OfficeName || "",
        location: row.item.LocationId,
        condition: row.item.Condition || "",
        removeAssignment: !row.item.IsAssigned,
        ItemDtlId: row.item.ItemDtlId || null,
        PropertyNo: row.item.PropertyNo || "",
      };

      this.additionalDetails = {
        supplier: row.item.SupplierId || null,
        manufacturer: row.item.ManufacturerId || null,
        assetTag: row.item.AssetTag || "",
        serialNumber: row.item.SerialNumber || "",
        model: row.item.Model || "",
      };

      await this.getCategories();
      this.assetInfo.assetCategory =
        this.assetCategoryOptions.find(
          (option) => option.value === row.item.RefCategoryId
        ) || null;

      await this.getSubcategories(row.item.RefCategoryId);
      this.assetInfo.assetSubcategory =
        this.assetSubcategoryOptions.find(
          (option) => option.value === row.item.SubcategoryId
        ) || null;

      // Generate formatted asset tag for Other Details if subcategory matches
      if (this.assetInfo.assetSubcategory && !row.item.AssetTag) {
        // this.generateAssetTag();
        // Update additionalDetails with the generated tag
        this.additionalDetails.assetTag = this.assetInfo.assetTag;
      }

      this.$bvModal.show("bv-modal-edit-asset");
    },

    // ── Employee modal helpers ─────────────────────────────────────────────
    openEmployeeModal(field) {
      this.lastClickedField = field;
      this.employeeModalContext = "addEdit";
      this.employeeFilter = "";
      this.employeeCurrentPage = 1;
      this.getEmployees();
    },
    openEmployeeModalForAction(field) {
      this.lastClickedField = field;
      this.employeeModalContext = "action";
      this.employeeFilter = "";
      this.employeeCurrentPage = 1;
      this.getEmployees();
    },
    closeEmployeeModal() {
      this.employeeFilter = "";
      this.employeeCurrentPage = 1;
      this.employeeList = [];
      this.lastClickedField = null;
      this.$bvModal.hide("bv-modal-employee-selection");
    },
    showOtherDetailsModal() {
      // Check if any additional details exist to determine update vs insert
      const hasExistingData =
        this.additionalDetails.supplier ||
        this.additionalDetails.manufacturer ||
        this.additionalDetails.assetTag ||
        this.additionalDetails.serialNumber ||
        this.additionalDetails.model;

      this.forUpdate = hasExistingData;
      console.log(this.forUpdate);
      console.log("Additional details found:", hasExistingData);

      this.$bvModal.show("bv-modal-other-details");
    },
    closeOtherDetailsModal() {
      this.$bvModal.hide("bv-modal-other-details");
    },
    async saveOtherDetails() {
      try {
        // Use the forUpdate flag to determine update vs insert
        let res;
        if (this.forUpdate) {
          // Update existing details
          res = await axios({
            method: "PUT",
            url: `${this.$axios.defaults.baseURL}/items/update-details/${this.assetInfo.ItemDtlId}`,
            data: {
              SupplierId: this.additionalDetails.supplier || null,
              ManufacturerId: this.additionalDetails.manufacturer || null,
              SerialNumber: this.additionalDetails.serialNumber || "",
              Model: this.additionalDetails.model || "",
              DisposalId: null,
              Proceeds: 0,
              Reason: "",
              AssetTag: this.additionalDetails.assetTag || "",
              ItemHdrId: this.assetInfo.itemHdrId || "",
              PrNo: this.encodingIncoming?.PrNo || null,
              user_id: localStorage.id || "",
            },
            headers: {
              "Content-Type": "application/json",
            },
          });
        } else {
          // Insert new details
          res = await axios({
            method: "POST",
            url: `${this.$axios.defaults.baseURL}/items/insert-details`,
            data: {
              SupplierId: this.additionalDetails.supplier || null,
              ManufacturerId: this.additionalDetails.manufacturer || null,
              SerialNumber: this.additionalDetails.serialNumber || "",
              Model: this.additionalDetails.model || "",
              DisposalId: null,
              Proceeds: 0,
              Reason: "",
              AssetTag: this.additionalDetails.assetTag || "",
              ItemHdrId: this.assetInfo.itemHdrId || "",
              PrNo: this.encodingIncoming?.PrNo || null,
              user_id: localStorage.id || "",
            },
            headers: {
              "Content-Type": "application/json",
            },
          });
        }

        this.showAlert("Other details saved successfully!", "success");
        this.encodingIncoming = null;
        await this.getAllAssets();
        this.closeOtherDetailsModal();
      } catch (error) {
        console.error("Failed to save other details", error);
        this.showAlert("Failed to save other details", "danger");
      }
    },
    onEmployeeSelected(items) {
      if (items && items.length > 0) {
        const emp = items[0];
        const name =
          emp.AccountName ||
          emp.name ||
          `${emp.FirstName || ""} ${emp.LastName || ""}`.trim() ||
          "Unknown";
        const empId =
          emp.EmpId ||
          emp.id ||
          emp.AccountId ||
          emp.employee_id ||
          emp.EmployeeId ||
          "";

        if (this.employeeModalContext === "action") {
          // Assign / Transfer panels
          if (this.lastClickedField === "accountable") {
            this.actionDetails.accountableEmployee = name;
            this.actionDetails.accountableEmployeeID = empId;
            if (this.actionDetails.sameAsActualUser) {
              this.actionDetails.actualUser = name;
              this.actionDetails.actualUserID = empId;
            }
          } else {
            this.actionDetails.actualUser = name;
            this.actionDetails.actualUserID = empId;
          }
        } else {
          // Add / Edit modals - store as object for display and value
          if (this.lastClickedField === "accountable") {
            this.assetInfo.accountableEmployee = name;
            this.assetInfo.accountableEmployeeID = empId;
            if (this.assetInfo.sameAsActualUser) {
              this.assetInfo.actualUser = name;
              this.assetInfo.actualUserID = empId;
            }
          } else {
            this.assetInfo.actualUser = name;
            this.assetInfo.actualUserID = empId;
          }
        }

        this.$bvModal.hide("bv-modal-employee-selection");
        this.lastClickedField = null;
      }
    },

    // ── Assign / Transfer / Unassign panel toggles ────────────────────────
    showAssignNewSection() {
      this.resetActionDetails();
      this.showUnassignPanel = false;
      this.showTransferPanel = false;
      this.showAssignPanel = !this.showAssignPanel;
    },
    showTransferSection() {
      this.resetActionDetails();
      this.showUnassignPanel = false;
      this.showAssignPanel = false;
      this.showTransferPanel = !this.showTransferPanel;
    },
    showUnassignSection() {
      this.resetActionDetails();
      this.showAssignPanel = false;
      this.showTransferPanel = false;
      this.showUnassignPanel = !this.showUnassignPanel;
    },
    resetActionDetails() {
      this.actionDetails = {
        accountableEmployee: "",
        accountableEmployeeID: null,
        actualUser: "",
        actualUserID: null,
        sameAsActualUser: false,
        departmentAssigned: null,
        location: null,
        condition: "",
        remarks: "",
        unassignRemarks: "",
      };
    },

    // ── Confirm actions ───────────────────────────────────────────────────
    async confirmAssignAsset() {
      if (!this.assetDetails.ItemHdrId || this.isAssetAssigned(this.assetDetails)) return;
      if (!this.actionDetails.accountableEmployee.trim()) { this.showAlert("Please enter an accountable employee.", "warning"); return; }
      try {
        const assignmentData = {
          ItemHdrId: this.assetDetails.ItemHdrId || null,
          IsTransfer: false,
          AssignmentId: null,
          AssignedEmpId: this.actionDetails.accountableEmployeeID || "",
          EmployeeAssigned: this.actionDetails.accountableEmployee || "",
          UserEmpId: this.actionDetails.actualUserID,
          EmployeeUser: this.actionDetails.actualUser || "",
          AssignedFuncPerOfficeId:
            this.actionDetails.departmentAssigned || null,
          LocationId: this.actionDetails.location || null,
          Condition: this.actionDetails.condition || "",
          Remarks: this.actionDetails.remarks || "",
          CreatedBy: localStorage.id,
          UpdatedBy: localStorage.id,
        };
        await this.$axios.post(
          `${this.$axios.defaults.baseURL}/items/assign`,
          assignmentData
        );
        this.showAlert("Asset assigned successfully!", "success");
        this.showAssignPanel = false;
        this.$bvModal.hide("bv-modal-asset-details");
        this.getAllAssets();
      } catch (error) {
        console.error("Failed to assign asset", error);
        this.showAlert("Failed to assign asset", "danger");
      }
    },
    async confirmTransferAsset() {
      try {
        const assignmentData = {
          AssignedEmpId: this.actionDetails.accountableEmployeeID || "",
          EmployeeAssigned: this.actionDetails.accountableEmployee || "",
          UserEmpId: this.actionDetails.actualUserID || "",
          EmployeeUser: this.actionDetails.actualUser || "",
          AssignedFuncPerOfficeId:
            this.actionDetails.departmentAssigned || null,
          LocationId: this.actionDetails.location || null,
          Condition: this.actionDetails.condition || "",
          Remarks: this.actionDetails.remarks || "",
          UpdatedBy: localStorage.id,
        };

        await this.$axios.put(
          `${this.$axios.defaults.baseURL}/items/transfer/${this.assetDetails.AssignmentId}`,
          assignmentData
        );
        this.showAlert("Asset transferred successfully!", "success");
        this.showTransferPanel = false;
        this.$bvModal.hide("bv-modal-asset-details");
        this.getAllAssets();
      } catch (error) {
        console.error("Failed to transfer asset", error);
        this.showAlert("Failed to transfer asset", "danger");
      }
    },
    async confirmUnassignAsset() {
      try {
        await this.$axios.put(
          `${this.$axios.defaults.baseURL}/items/unassign/${this.assetDetails.AssignmentId}`,
          {
            EmployeeAssigned: this.assetDetails.EmployeeAssigned || "",
            EmployeeUser: this.assetDetails.EmployeeUser || "",
            UpdatedBy: localStorage.id,
          }
        );
        this.showAlert("Asset unassigned successfully!", "success");
        this.showUnassignPanel = false;
        this.$bvModal.hide("bv-modal-asset-details");
        this.getAllAssets();
      } catch (error) {
        console.error("Failed to unassign asset", error);
        this.showAlert("Failed to unassign asset", "danger");
      }
    },

    // ── Selection helpers ─────────────────────────────────────────────────
    getSelectionId(item) {
      return this.activeTab === "new-pending" ? (item.IncomingAssetId || item.ItemHdrId) : (item.ItemDtlId || item.PropertyNo || item.ItemHdrId);
    },
    toggleSelection(item) {
      const id = this.getSelectionId(item);
      if (item.selected) {
        if (!this.selectedItems.find((s) => this.getSelectionId(s) === id)) {
          this.selectedItems.push(item);
        }
      } else {
        this.selectedItems = this.selectedItems.filter(
          (s) => this.getSelectionId(s) !== id
        );
      }
      const eligible = this.paginatedItems.filter(item => this.activeTab === "new-pending" || item.PropertyNo);
      this.selectAll = eligible.length > 0 && eligible.every(item => this.selectedItems.some(s => this.getSelectionId(s) === this.getSelectionId(item)));
    },
    toggleSelectAll(value) {
      const eligible = this.paginatedItems.filter(item => this.activeTab === "new-pending" || item.PropertyNo);
      this.paginatedItems.forEach(item => { this.$set(item, "selected", value && eligible.includes(item)); });
      this.selectedItems = value ? [...eligible] : [];
    },

    openTransferIncomingConfirm() {
      if (this.selectedItems.length === 0) {
        this.$bvToast.toast("Please select at least one incoming asset", {
          title: "Warning",
          variant: "warning",
          solid: true,
        });
        return;
      }
      this.$bvModal.show("bv-modal-confirm-transfer-incoming");
    },
    async confirmTransferIncoming() {
      this.$bvModal.hide("bv-modal-confirm-transfer-incoming");
      await this.transferSelectedIncoming();
    },
    async transferSelectedIncoming() {
      if (this.selectedItems.length === 0) {
        this.$bvToast.toast("Please select at least one incoming asset", {
          title: "Warning",
          variant: "warning",
          solid: true,
        });
        return;
      }

      this.isTransferring = true;
      try {
        const items = this.selectedItems.map((item) => ({
          IncomingAssetId: item.IncomingAssetId,
          PrNo: item.PrNo,
          PONo: item.PONo,
          RefAccountId: item.RefAccountId,
          FuncPerOfficeId: item.FuncPerOfficeId,
          RefCategoryId: item.RefCategoryId || null,
          UnitId: item.UnitId || null,
          Description: item.Description,
          UnitCost: item.UnitCost,
          Quantity: item.Quantity || 1,
          SubcategoryId: item.SubcategoryId || null,
          StatusId: item.StatusId || 7,
        }));

        await this.$axios.post(
          `${this.$axios.defaults.baseURL}/items/transfer-incoming-assets`,
          {
            items,
            CreatedBy: localStorage.id,
          }
        );

        this.showAlert(
          `${items.length} incoming asset(s) transferred to All Assets successfully!`,
          "success"
        );
        this.selectedItems = [];
        this.selectAll = false;
        this.paginatedItems.forEach((item) => {
          item.selected = false;
        });
        await this.getAllAssets();
      } catch (error) {
        console.error("Failed to transfer incoming assets", error);
        this.showAlert(
          error.response?.data?.error || "Failed to transfer incoming assets",
          "danger"
        );
      } finally {
        this.isTransferring = false;
      }
    },

    // ── QR Code ───────────────────────────────────────────────────────────
    generateMultipleQRCodes() {
      if (this.selectedItems.length === 0) {
        this.$bvToast.toast("Please select at least one item", {
          title: "Warning",
          variant: "warning",
          solid: true,
        });
        return;
      }
      const qrPromises = this.selectedItems.map((item) => {
        const assetTag = String(item.PropertyNo || "").trim();
        if (!assetTag) return Promise.resolve(null);
        return QRCode.toDataURL(assetTag, {
          width: 200,
          margin: 1,
          color: { dark: "#000000", light: "#FFFFFF" },
        }).then((url) => ({ assetTag, url, amount: item.UnitCost, office: item.OfficeName || item.Office, propertyLabel: true }));
      });
      Promise.all(qrPromises)
        .then((results) => {
          const validResults = results.filter((r) => r !== null);
          if (validResults.length === 0) {
            this.$bvToast.toast(
              "No valid Property No. found in selected items",
              { title: "Error", variant: "danger", solid: true }
            );
            return;
          }
          const printContent = this.generateMultiplePrintContent(validResults);
          const printWindow = window.open("", "_blank");
          printWindow.document.write(printContent);
          printWindow.document.close();
          printWindow.onload = function () {
            printWindow.print();
            printWindow.close();
          };
        })
        .catch((error) => {
          console.error("Error generating QR codes:", error);
          this.$bvToast.toast("Failed to generate QR codes", {
            title: "Error",
            variant: "danger",
            solid: true,
          });
        });
    },
    escapePrintText(value) { return String(value == null ? "" : value).replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c])); },
    generateMultiplePrintContent(qrData) {
      const qrCodesHtml = qrData
        .map(
          ({ assetTag, url, amount, office, propertyLabel }) => `
        <div class="sticker-item">
          <div class="sticker-container">
            <div class="details-column">
              <div class="logo-header"><img src="city_logo.png" class="logo-img" alt="LOGO"></div>
              <div class="city-label">City Government of Koronadal</div>
              <div class="info-section">
                <div class="property-no">${this.escapePrintText(assetTag)}</div>
                <div class="asset-label">${propertyLabel ? "Property No." : "ICT Asset Tag"}</div>
                ${propertyLabel ? `<div class="print-detail">${this.escapePrintText(office || "—")}</div><div class="print-detail">Amount: ${amount == null || amount === "" ? "—" : this.escapePrintText("₱" + this.formatCurrency(amount))}</div>` : ""}
              </div>
            </div>
            <div class="qr-container"><img src="${url}" alt="QR"></div>
          </div>
        </div>
      `
        )
        .join("");
      return `<!DOCTYPE html><html><head><title>Multiple QR Codes</title><style>
.aims-page-loader { position: fixed; inset: 0; z-index: 1200; background: rgba(245,248,252,.94); display: flex; align-items: center; justify-content: center; }
.aims-page-loader-content { display: flex; flex-direction: column; align-items: center; gap: 12px; color: #0b345f; padding: 24px; text-align: center; }
.aims-page-loader-content small { color: #52657b; font-size: 12px; }
        @page { size: 70mm 30mm; margin: 0; }
        html, body { width: 70mm; height: auto; margin: 0; padding: 0; background-color: white; font-family: Arial, sans-serif; }
        .sticker-container { width: 70mm; height: 30mm; display: flex; flex-direction: row; align-items: center; justify-content: space-between; box-sizing: border-box; padding: 1.5mm; }
        .details-column { flex: 1; display: flex; flex-direction: column; justify-content: center; align-items: center; height: 100%; text-align: center; overflow: hidden; }
        .logo-header { height: 7mm; margin-bottom: 1mm; }
        .logo-img { max-height: 100%; object-fit: contain; }
        .city-label { font-size: 6pt; font-weight: bold; text-transform: uppercase; border-bottom: 0.5pt solid black; width: 90%; padding-bottom: 0.5mm; margin-bottom: 1.5mm; line-height: 1; }
        .property-no { font-size: 11pt; font-family: 'Arial Black', sans-serif; font-weight: 900; margin-bottom: 1mm; line-height: 1; }
        .print-detail { font-size: 5pt; font-weight: 400; line-height: 1.05; overflow-wrap: anywhere; max-height: 3em; overflow: hidden; }
        .asset-label { font-size: 5.5pt; text-transform: uppercase; letter-spacing: 0.5px; }
        .qr-container { width: 27mm; height: 27mm; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
        .qr-container img { max-width: 100%; max-height: 100%; display: block; }
        .sticker-item { page-break-after: always; width: 70mm; height: 30mm; }
      
/* Reference-inspired asset register */
.mainContainer #assetTable { border: 0 !important; border-collapse: separate; border-spacing: 0; background: #fff; }
.mainContainer #assetTable thead th { background: #f3f5f7 !important; color: #657386 !important; font-size: 10px; font-weight: 600; letter-spacing: .045em; text-transform: uppercase; border: 0 !important; padding: 10px 7px; vertical-align: middle; }
.mainContainer #assetTable tbody td { background: transparent; border: 0 !important; border-bottom: 1px solid #f0f2f5 !important; padding: 15px 7px; vertical-align: middle; font-size: 12px; }
.mainContainer #assetTable tbody tr:hover { background: #f7faff; }
.mainContainer #assetTable .asset-primary, .mainContainer #assetTable td b { color: #172c43; font-size: 13px; font-weight: 600; }
.mainContainer #assetTable .asset-secondary, .mainContainer #assetTable td small { color: #637286; font-size: 11px; line-height: 1.5; margin-top: 3px; }
.mainContainer #assetTable .td-description { width: 27%; }
.mainContainer #assetTable.asset-ict-table .td-description { width: 25%; }
.asset-identity { display: flex; align-items: center; gap: 8px; min-width: 0; }
.asset-identity-icon { display: flex; align-items: center; justify-content: center; flex: 0 0 32px; height: 32px; border-radius: 8px; background: #1559a6; color: #fff; }
.asset-identity-copy { min-width: 0; flex: 1; overflow-wrap: anywhere; }
.asset-status-pill { display: inline-flex; align-items: center; gap: 4px; border-radius: 6px; background: #f0f3f6; color: #52657b; padding: 3px 6px; font-size: 11px; font-weight: 600; max-width: 100%; }
.asset-status-dot { width: 5px; height: 5px; border-radius: 50%; background: currentColor; flex-shrink: 0; }
.asset-status-good { background: #eaf6ef; color: #167344; }
.asset-status-bad { background: #fceeee; color: #a53030; }
.mainContainer #assetTable .asset-action-toggle { background: #f0f3f6; border-radius: 7px; color: #173b68; }
@media(max-width: 1000px) { .asset-identity-icon { display: none; } .mainContainer #assetTable tbody td { padding: 10px 4px; } }

.mainContainer #assetTable.asset-incoming-table .td-description { width: 35%; }
.mainContainer #assetTable.asset-ict-table .td-description { width: 27%; }
.asset-incoming-icon { background: #0b345f; }
.asset-assignment { font-size: 11px; color: #637286; }
.asset-assignment-active { color: #167344; font-weight: 600; }
.mainContainer #assetTable .asset-identity-copy .asset-primary { line-height: 1.5; }

/* Consistent register table styling across all three asset tabs. */
.mainContainer #assetTable thead th { background:#e9edf2 !important; text-transform:none; font-size:12px !important; letter-spacing:0; padding:12px 7px; }
.mainContainer #assetTable tbody td { padding:15px 7px; border-right:1px solid #f0f2f5 !important; }
.mainContainer #assetTable tbody td:last-child { border-right:0 !important; }
@media(max-width:1000px){.mainContainer #assetTable tbody td,.mainContainer #assetTable thead th{padding:9px 4px}}
</style></head><body>${qrCodesHtml}</body></html>`;
    },

    async generateBatchTags() {
      const { prefix, start, end } = this.batchGen;
      const qrPromises = [];

      for (let i = start; i <= end; i++) {
        const assetTag = `${prefix}-${i.toString().padStart(4, "0")}`;
        qrPromises.push(
          QRCode.toDataURL(assetTag, {
            width: 200,
            margin: 1,
            color: { dark: "#000000", light: "#FFFFFF" },
          }).then((url) => ({ assetTag, url }))
        );
      }

      try {
        const results = await Promise.all(qrPromises);
        const printContent = this.generateMultiplePrintContent(results);
        const printWindow = window.open("", "_blank");
        printWindow.document.write(printContent);
        printWindow.document.close();
        printWindow.onload = function () {
          printWindow.print();
          printWindow.close();
        };
        this.$bvModal.hide("bv-modal-batch-tags");
      } catch (error) {
        console.error("Error generating batch tags:", error);
        this.showAlert("Failed to generate batch tags", "danger");
      }
    },

    // ── Misc ──────────────────────────────────────────────────────────────
    viewMaintenance(row) {
      if (!row.item.ItemHdrId) {
        this.showAlert("This incoming asset has no maintenance record yet.", "warning");
        return;
      }
      try {
        this.$router.push(`/assets/${row.item.ItemHdrId}`);
      } catch (e) {
        console.log("Error passing Employee ID: ", e);
      }
    },
    getStatusId(statusText) {
      const map = { Serviceable: "7", Unserviceable: "8", Disposed: "9" };
      return map[statusText] || "7";
    },
    getStatusText(statusId) {
      const map = { 7: "Serviceable", 8: "Unserviceable", 9: "Disposed" };
      return map[statusId] || "Serviceable";
    },
    resetAssetForm() {
      this.assetInfo = {
        status: "Serviceable",
        assetAccount: null,
        assetCategory: null,
        assetSubcategory: null,
        assetTag: "",
        unit: null,
        assetDepartment: null,
        dateAcquired: "",
        itemDescription: "",
        cost: null,
        noWarranty: "false",
        hasWarranty: "false",
        removeAssignment: false,
        accountableEmployee: "",
        accountableEmployeeID: null,
        actualUser: "",
        actualUserID: null,
        sameAsActualUser: false,
        departmentAssigned: null,
        location: null,
        condition: "",
        remarks: "",
        itemHdrId: null,
        ItemDtlId: null,
        PropertyNo: "",
      };
      this.assetCategoryOptions = [];
      this.assetSubcategoryOptions = [];
    },
    cancelAssetDetails() {
      this.resetAssetForm();
      this.isEditMode = false;
      this.encodingIncoming = null;
      this.$bvModal.hide("bv-modal-add-asset");
      this.$bvModal.hide("bv-modal-edit-asset");
    },
    initializeAddAsset() {
      this.isEditMode = false;
      // Load all available subcategories for adding assets
      this.getSubcategories();
    },
    async closeModalView() {
      this.$refs.assetTable.clearSelected();
      this.associatedIctAssets = [];
      this.$bvModal.hide("bv-modal-asset-details");
    },

    async saveAsset() {
      try {
        const assetData = {
          Qty: "1",
          RefAccountId: this.assetInfo.assetAccount,
          RefCategoryId:
            this.assetInfo.assetCategory?.value || this.assetInfo.assetCategory,
          SubcategoryId:
            this.assetInfo.assetSubcategory?.value ||
            this.assetInfo.assetSubcategory,
          FuncPerOfficeId: this.assetInfo.assetDepartment,
          DateAcquired: this.assetInfo.dateAcquired,
          Description: this.assetInfo.itemDescription,
          UnitId: this.assetInfo.unit,
          UnitCost: this.assetInfo.cost,
          StatusId: this.getStatusId(this.assetInfo.status),
          IsActive: "1",
          IsDonation: "0",
          Remarks: this.assetInfo.remarks,
          PoNo: this.encodingIncoming?.PONo || null,
          assetTag: this.assetInfo.assetTag,
          CreatedBy: localStorage.id,
          HasWarranty: this.assetInfo.hasWarranty === "true" ? true : false,
          WarrantyPeriod: this.assetInfo.warrantyPeriod || null,
          DateExpired:
            this.assetInfo.warrantyPeriod && this.assetInfo.dateAcquired
              ? this.calculatedDateExpired
              : null,
        };
        const res = await this.$axios.post(
          `${this.$axios.defaults.baseURL}/items/insert`,
          assetData
        );
        this.assetInfo.itemHdrId =
          res.data?.item_hdr_id || res.data?.ItemId || res.data?.itemId || null;

        // Capture the employee IDs BEFORE resetting form
        const itemHdrId = this.assetInfo.itemHdrId;

        this.showAlert("Asset saved successfully!", "success");
        this.$bvModal.hide("bv-modal-add-asset");
        this.getAllAssets();

        // Return captured IDs along with itemHdrId
        return { itemHdrId };
      } catch (error) {
        console.error("Failed to save asset", error);
        this.showAlert("Failed to save asset", "danger");
        throw error;
      }
    },
    async saveAssetChanges() {
      if (!String(this.assetInfo.itemDescription || "").trim() || !this.assetInfo.assetAccount) {
        this.showAlert("Asset account and item description are required.", "warning");
        return;
      }
      try {
        let itemHdrId = null;

        if (this.isEditMode) {
          // Update existing asset
          const assetData = {
            ItemId: this.assetInfo.itemHdrId,
            Qty: "1",
            RefAccountId: this.assetInfo.assetAccount,
            RefCategoryId:
              this.assetInfo.assetCategory?.value ||
              this.assetInfo.assetCategory,
            SubcategoryId:
              this.assetInfo.assetSubcategory?.value ||
              this.assetInfo.assetSubcategory,
            FuncPerOfficeId: this.assetInfo.assetDepartment,
            DateAcquired: this.assetInfo.dateAcquired,
            Description: this.assetInfo.itemDescription,
            UnitId: this.assetInfo.unit,
            UnitCost: this.assetInfo.cost,
            StatusId: this.getStatusId(this.assetInfo.status),
            IsActive: "1",
            IsDonation: "0",
            Remarks: this.assetInfo.remarks,
            assetTag: this.assetInfo.assetTag,
            UpdatedBy: localStorage.id,
            HasWarranty: this.assetInfo.hasWarranty === "true" ? true : false,
            WarrantyPeriod: this.assetInfo.warrantyPeriod || null,
            DateExpired:
              this.assetInfo.warrantyPeriod && this.assetInfo.dateAcquired
                ? this.calculatedDateExpired
                : null,
          };
          await this.$axios.put(
            `${this.$axios.defaults.baseURL}/items/update/${this.assetInfo.itemHdrId}`,
            assetData
          );
          this.showAlert("Asset updated successfully!", "success");
          this.$bvModal.hide("bv-modal-edit-asset");
          this.getAllAssets();
          itemHdrId = this.assetInfo.itemHdrId;
        } else {
          // Create new asset
          const result = await this.saveAsset();
          itemHdrId = result.itemHdrId;
        }

        if (!this.assetInfo.removeAssignment) {
          const assignmentData = {
            ItemHdrId: itemHdrId || null,
            IsTransfer: false,
            AssignmentId: null,
            AssignedEmpId: this.assetInfo.accountableEmployeeID || "",
            EmployeeAssigned: this.assetInfo.accountableEmployee || "",
            UserEmpId: this.assetInfo.actualUserID || "",
            EmployeeUser: this.assetInfo.actualUser || "",
            AssignedFuncPerOfficeId: this.assetInfo.departmentAssigned || null,
            LocationId: this.assetInfo.location || null,
            Condition: this.assetInfo.condition || "",
            Remarks: this.assetInfo.remarks || "",
            CreatedBy: localStorage.id,
            UpdatedBy: localStorage.id,
          };
          await this.$axios.post(
            `${this.$axios.defaults.baseURL}/items/assign`,
            assignmentData
          );
          this.resetAssetForm();
          this.showAlert("Asset and assignment saved successfully!", "success");
        } else {
          this.resetAssetForm();
          this.showAlert("Asset saved successfully!", "success");
        }

        if (this.encodingIncoming) {
          const incomingId = this.encodingIncoming.IncomingAssetId;
          if (incomingId && !this.encodedIncomingIds.includes(incomingId)) {
            this.encodedIncomingIds.push(incomingId);
          }
        }
      } catch (error) {
        console.error("Failed to save asset changes", error);
        this.showAlert("Failed to save asset changes", "danger");
      }
    },
  },
};
</script>
<style scoped>
.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.section-header i,
.section-header .section-title {
  flex: 1;
}

.section-header .section-title {
  margin-left: 8px;
}

.property-no-badge {
  background: linear-gradient(135deg, #0b345f 0%, #1e4d8b 100%);
  color: white;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-left: auto;
  margin-right: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
  white-space: nowrap;
}

.assignment-section {
  background: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 20px;
}

.assignment-info {
  background: white;
}

.assignment-row {
  display: flex;
  gap: 20px;
  margin-bottom: 15px;
}

.assignment-item {
  flex: 1;
  min-width: 200px;
}

.assignment-item.full-width {
  flex: 1;
}

.assignment-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #6c757d;
  margin-bottom: 5px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.assignment-value {
  font-size: 0.9rem;
  color: #495057;
  margin: 0;
  padding: 8px 12px;
  background: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 4px;
  min-height: 40px;
  display: flex;
  align-items: center;
}

.status-badge {
  font-size: 0.8rem;
  padding: 6px 12px;
  border-radius: 20px;
  font-weight: 500;
}

/* Asset Tabs Styles */
.asset-tabs {
  display: flex;
  gap: 10px;
  border-bottom: 2px solid #e9ecef;
  margin-bottom: 20px;
}

.tab-button {
  padding: 10px 20px;
  background: none;
  border: none;
  border-bottom: 3px solid transparent;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  color: #6c757d;
  transition: all 0.3s ease;
  margin-bottom: -2px;
}

.tab-button:hover {
  color: #008ed8;
}

.tab-button.active {
  color: #008ed8;
  border-bottom-color: #008ed8;
}

/* Confirm transfer modal */
.transfer-confirm-list {
  max-height: 220px;
  overflow-y: auto;
  padding-left: 18px;
  font-size: 0.85rem;
  line-height: 1.6;
}

/* Associate ICT Assets - two column layout */
.ict-association-left {
  border-right: 1px solid #e9ecef;
}

.ict-details-card {
  background: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 14px 16px;
  height: 100%;
}

.ict-details-header {
  display: flex;
  align-items: center;
  font-size: 0.9rem;
  font-weight: 600;
  color: #0b345f;
  padding-bottom: 10px;
  margin-bottom: 10px;
  border-bottom: 1px solid #dee2e6;
}

.ict-details-list {
  margin: 0;
}

.ict-details-item {
  display: flex;
  gap: 10px;
  margin-bottom: 8px;
  font-size: 0.8rem;
}

.ict-details-item dt {
  flex: 0 0 105px;
  color: #6c757d;
  font-weight: 600;
  margin: 0;
}

.ict-details-item dd {
  flex: 1;
  min-width: 0;
  color: #212529;
  margin: 0;
  word-break: break-word;
}

.ict-linked-summary {
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid #dee2e6;
  font-size: 0.8rem;
  font-weight: 600;
  color: #0b345f;
}

.ict-association-right {
  min-width: 0;
}

@media (max-width: 991.98px) {
  .ict-association-left {
    border-right: 0;
    border-bottom: 1px solid #e9ecef;
    padding-bottom: 14px;
    margin-bottom: 14px;
  }
}

/* Associate ICT Assets - Currently Linked To column */
.linked-asset-cell {
  max-width: 280px;
  white-space: normal;
  word-break: break-word;
}

.linked-description {
  line-height: 1.35;
}

.linked-toggle {
  font-size: 11px;
  line-height: 1;
  text-decoration: underline;
  vertical-align: baseline;
}
</style>

<style>
#assetTable .asset-primary { font-size: 13px; font-weight: 600; color: #0b345f; line-height: 1.4; }
#assetTable .asset-secondary, #assetTable td small { display: block; font-size: 11px; color: #52657b; line-height: 1.45; overflow-wrap: anywhere; }
#assetTable td b { font-weight: 600; color: #0b345f; }
#assetTable.asset-ict-table .td-description { width: 25%; }
.modal .asset-description-secondary { font-size: 13px; color: #52657b; line-height: 1.5; overflow-wrap: anywhere; }
.modal .property-no { font-size: 20px; font-weight: 700; color: #0b345f; }
.asset-table-overlay { margin-top: 16px; min-height: 220px; width: 100%; min-width: 0; }
.asset-table-overlay .b-overlay { z-index: 5 !important; }
.asset-loading-state { display: flex; flex-direction: column; align-items: center; gap: 12px; color: #0b345f; font-size: 14px; font-weight: 600; white-space: nowrap; }
.asset-table-overlay .b-table-sticky-header, .asset-table-overlay .table-responsive { width: 100%; max-width: 100%; margin-bottom: 0; }
#assetTable { table-layout: fixed; width: 100% !important; min-width: 0; }
#assetTable th, #assetTable td { padding: 9px 7px; overflow-wrap: anywhere; white-space: normal; }
#assetTable th { font-size: 12px; }
#assetTable td small { font-size: 12px; }
#assetTable .subcategory-warning-badge { white-space: normal; }
#assetTable.asset-ict-table { table-layout: auto; min-width: 1050px; }
#assetTable.asset-ict-table .td-description { width: 26%; min-width: 190px; }
@media (max-width: 1100px) { #assetTable:not(.asset-ict-table) { min-width: 760px; } }
#assetTable .td-description { width: 34%; min-width: 0; font-size: 14px; line-height: 1.5; white-space: normal !important; overflow-wrap: anywhere; }
#assetTable .asset-action-toggle { width: 32px; min-width: 32px; padding: 2px 6px; color: #0b345f; }
.asset-ellipsis { font-size: 22px; line-height: 1; display: inline-block; }
#bv-modal-asset-details .asset-title { font-size: 24px; line-height: 1.4; overflow-wrap: anywhere; white-space: normal; }
#bv-modal-asset-details .asset-details-header > div { flex: 1; min-width: 0; }
/* All Assets - rows needing a Subcategory value */
.row-needs-subcategory,
.row-needs-subcategory > td {
  background-color: #fff3cd !important;
}

.row-needs-subcategory > td:first-child {
  box-shadow: inset 4px 0 0 #f0ad4e;
}

.subcategory-warning-badge {
  font-size: 10px;
  white-space: nowrap;
}
</style>

<style>
.mainContainer #assetTable { border-collapse: collapse; table-layout: fixed !important; width:100% !important; min-width:0 !important; }
.mainContainer #assetTable thead th { background:#edf1f5 !important; color:#334155 !important; text-transform:none; letter-spacing:0; font-size:12px !important; font-weight:600; padding:10px 8px; border:1px solid #e2e7ee !important; }
.mainContainer #assetTable tbody td { padding:10px 8px; font-size:12px; border:1px solid #e8ecf1 !important; vertical-align:middle; }
.mainContainer #assetTable .asset-identity { display:block; }
.mainContainer #assetTable .asset-primary,.mainContainer #assetTable td b { font-size:12px; font-weight:600; color:#243951; }
.mainContainer #assetTable .asset-secondary { font-size:11px; color:#52657b; margin-top:2px; }
.mainContainer #assetTable .asset-normal-status { display:inline-block; font-size:11px; font-weight:600; padding:4px 7px; border-radius:4px; white-space:normal; }
.mainContainer #assetTable .asset-normal-status.badge-success { background:#198754; color:white; }
.mainContainer #assetTable .asset-normal-status.badge-danger { background:#c03939; color:white; }
.mainContainer #assetTable .asset-normal-status.badge-warning { background:#ffdf85; color:#664600; }
.mainContainer #assetTable .asset-normal-status.badge-primary { background:#1559a6; color:white; }
.mainContainer #assetTable .asset-normal-status.badge-secondary { background:#64748b; color:white; }
@media(max-width:1000px){.mainContainer #assetTable tbody td,.mainContainer #assetTable thead th{padding:7px 4px}}
</style>

<style>
.mainContainer #assetTable .asset-info-block { display:block; min-width:0; line-height:1.45; overflow-wrap:anywhere; }
.mainContainer #assetTable .asset-info-block .asset-primary { font-size:13px; font-weight:600; }
.mainContainer #assetTable .asset-info-block .asset-secondary { font-size:11px; color:#52657b; margin-top:2px; }
.mainContainer #assetTable .asset-info-block .badge { margin-top:4px; }
</style>

<style>
.mainContainer #assetTable { border:0 !important; }
.mainContainer #assetTable thead th { border:0 !important; border-bottom:1px solid #dce3eb !important; }
.mainContainer #assetTable tbody td { border:0 !important; border-bottom:1px solid #edf0f4 !important; padding-top:13px; padding-bottom:13px; }
.mainContainer #assetTable tbody tr:last-child td { border-bottom:0 !important; }
.mainContainer #assetTable .asset-info-block .asset-primary { margin-bottom:5px; }
.mainContainer #assetTable .asset-info-block .asset-secondary { margin-top:3px; line-height:1.5; }
.mainContainer #assetTable .asset-info-block .asset-secondary + .asset-secondary { padding-top:4px; margin-top:4px; border-top:1px solid #edf0f4; }
.mainContainer #assetTable .asset-identity-copy .asset-secondary { margin-top:5px; }
</style>

<style>
.asset-search-select.v-select .vs__dropdown-toggle { min-height:36px; align-items:center; background:#fff; }
.asset-search-select.v-select .vs__selected-options { display:flex !important; flex:1 1 0; min-width:0; flex-wrap:nowrap; align-items:center; }
.asset-search-select.v-select .vs__search { flex:1 1 0 !important; width:0 !important; min-width:0; margin:0 !important; padding:4px 7px !important; opacity:1 !important; font-size:12px; }
.asset-search-select.v-select .vs__selected { position:static !important; min-width:0; max-width:100%; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-size:12px; margin:0 4px; }
.asset-search-select.vs--open .vs__selected { display:none !important; }
.asset-search-select.vs--open .vs__search { width:100% !important; }
.asset-search-select .vs__actions { flex-shrink:0; }
</style>

<style>
.inventory-entry-form .inventory-entry-heading{font-size:14px;font-weight:700;color:#173b68;border-bottom:1px solid #dce5ef;padding:8px 0;margin:8px 0 12px}.inventory-entry-form .form-group>label{font-weight:600;color:#263f59}.inventory-entry-form .form-control,.inventory-entry-form .vs__dropdown-toggle{min-height:36px;border-color:#d5e1ee;border-radius:5px}.inventory-entry-total{display:flex;justify-content:space-between;align-items:center;background:#eef5ff;padding:12px;border-radius:6px;margin:10px 0;color:#173b68}.inventory-entry-total strong{font-size:18px}
</style>

<style>
.aims-entry-modal .modal-content{border:0;border-radius:14px;box-shadow:0 18px 60px rgba(20,40,75,.18);overflow:hidden}.aims-entry-modal .modal-header{background:#fff!important;border-bottom:1px solid #e4e9f2;padding:16px 22px;align-items:center}.aims-entry-modal .modal-title-main{color:#203e82!important;font-size:19px;font-weight:700}.aims-entry-modal .modal-title-icon{background:#eaf0fa!important;color:#203e82!important;border-radius:9px}.aims-entry-modal .modal-body{background:#f5f7fb!important;padding:16px 20px}.aims-entry-modal .inventory-entry-form{background:#fff;border-radius:10px;padding:16px 18px}.aims-entry-modal .inventory-entry-heading,.aims-entry-modal .section-header{background:transparent!important;color:#203e82!important;border:0;border-bottom:1px solid #e5eaf2;border-radius:0;padding:10px 0;margin:8px 0 14px;font-size:14px;font-weight:700}.aims-entry-modal .section-title{color:#203e82!important}.aims-entry-modal .section-header{display:flex;align-items:center;flex-wrap:wrap;gap:8px}.aims-entry-modal .section-header>i{display:none}.aims-entry-modal .property-no-badge{background:#edf2fa!important;color:#203e82!important;border:0;border-radius:6px;padding:5px 9px;font-size:12px}.aims-entry-modal .entry-other-details{font-size:12px;color:#203e82;padding:5px 8px;margin-left:auto}.aims-entry-modal .form-group{margin-bottom:12px!important}.aims-entry-modal .form-group label{font-size:12px;font-weight:600;color:#34445e}.aims-entry-modal .form-control,.aims-entry-modal .vs__dropdown-toggle{min-height:38px;border:1px solid #d8e0ec;border-radius:7px;font-size:13px;box-shadow:none}.aims-entry-modal .form-control:focus,.aims-entry-modal .vs--open .vs__dropdown-toggle{border-color:#6586c2;box-shadow:0 0 0 3px rgba(32,62,130,.08)}.aims-entry-modal .form-control[readonly],.aims-entry-modal .form-control:disabled{background:#f0f3f8;color:#526178}.aims-entry-modal .input-group-text{background:#eef2f8;border-color:#d8e0ec;color:#203e82}.aims-entry-modal .input-group .form-control{border-radius:0 7px 7px 0}.aims-entry-modal .input-group:has(.input-group-append) .form-control{border-radius:7px 0 0 7px}.aims-entry-modal .modal-footer{background:#fff!important;border-top:1px solid #e4e9f2;padding:12px 22px}.aims-entry-modal .entry-footer-actions{display:flex;justify-content:flex-end;gap:8px;width:100%}.aims-entry-modal .entry-footer-actions .btn{min-width:105px;min-height:38px;border-radius:8px;font-weight:600;margin:0!important}.aims-entry-modal .entry-footer-actions .primaryBtn{background:#203e82!important;color:white!important;border:1px solid #203e82!important}.aims-entry-modal .entry-footer-actions .greyBtn{background:white!important;color:#34445e!important;border:1px solid #d8e0ec!important}@media(max-width:575px){.aims-entry-modal .modal-body{padding:8px}.aims-entry-modal .inventory-entry-form{padding:12px}.aims-entry-modal .modal-header,.aims-entry-modal .modal-footer{padding:12px}.aims-entry-modal .entry-footer-actions .btn{flex:1}}
</style>

<style>
.aims-assets-workspace #assetTable .asset-row-actions .asset-action-toggle { width:34px; min-width:34px; height:34px; padding:0 !important; display:inline-flex; align-items:center; justify-content:center; }
.aims-assets-workspace #assetTable .asset-description-info { color:#203e82; min-width:20px; text-decoration:none; }
</style>

<style>
.aims-assets-workspace .asset-filter-panel .asset-create-buttons .asset-batch-button, .aims-assets-workspace .asset-create-buttons .asset-batch-button { background:#000 !important; border:1px solid #000 !important; color:#fff !important; width:100%; min-height:38px; border-radius:8px; font-size:12px; white-space:normal; }
.aims-assets-workspace .asset-filter-panel .asset-create-buttons .asset-batch-button:hover, .aims-assets-workspace .asset-create-buttons .asset-batch-button:hover { background:#222 !important; }
@media(max-width:767px){ .aims-assets-workspace .asset-create-buttons { flex:0 0 100%; max-width:100%; } }
</style>

<style>
.asset-description-tooltip .tooltip-inner { width:max-content; max-width:440px; max-width:min(440px, calc(100vw - 32px)); padding:12px 16px; text-align:left; white-space:pre-wrap; overflow-wrap:anywhere; font-size:13px; line-height:1.55; }
</style>


<style>
.aims-assets-workspace .asset-filter-panel .asset-create-buttons .asset-add-button { background:#203e82 !important; border:1px solid #203e82 !important; color:#fff !important; width:100%; min-height:38px; border-radius:8px; font-size:12px; white-space:normal; }
.aims-assets-workspace .asset-filter-panel .asset-create-buttons .asset-add-button:hover { background:#173064 !important; }
</style>

<style>
.aims-entry-modal .assignment-actions { display:flex; flex-wrap:wrap; gap:8px; justify-content:flex-start; margin:12px 0; }
.aims-entry-modal .assignment-section { border:1px solid #dce4ef; border-radius:8px; padding:12px; background:#fff; }
</style>
