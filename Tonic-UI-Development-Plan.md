# Tonic UI Development Plan

## Backlogs
* [ ] `CI/CD` Changelog automation with GitHub Actions to automate release notes
    - Releases: https://github.com/trendmicro-frontend/tonic-ui/releases
* [ ] `DOCS` Component overview
  - Chakra UI 
    ![image](https://user-images.githubusercontent.com/447801/237008446-5baad6c1-ccc2-43f7-8bb3-b60902face1f.png)
* [ ] `DOCS` Provide charting examples
  - Need to gather input from the product team
* [ ] `FEAT` Support type information with the `.d.ts` declaration files for type checking
* [ ] `FEAT` A configuration provider that allows customizing default values as well as the theme #73
* [ ] `FEAT` `BREAKING CHANGE` Refactor the codebase to change the dependency of `@trendmicro/tmicon` to be optional. This will help to reduce bundle size by approximately ~240KB for users who do not require `TMIcons` in their applications.
* [ ] `TEST` Increase test coverage to exceed 80% or more
  - Codecov: https://app.codecov.io/gh/trendmicro-frontend/tonic-ui (+30% over past 6 months)
    ![codecov](https://user-images.githubusercontent.com/447801/236989098-6a472a09-c90e-4221-8cd6-9b71a99843d2.png)
* [x] `DOCS` Patterns > Notification https://github.com/trendmicro-frontend/tonic-ui/pull/666
    - Figma: https://www.figma.com/file/qR3IdWb1XrYc1ntrHzkCvF/Tonic-UI-Library-Enhancement?type=design&node-id=460-7307&t=XS8f8Cw7gyV0agKy-0
    - Scenarios: Notification Center, Alerts, Toasts, Modal/drawer toasts
* [x] `DOCS` Patterns > Table Display
    - Figma: https://www.figma.com/file/qR3IdWb1XrYc1ntrHzkCvF/Tonic-UI-Library-Enhancement?type=design&node-id=1002-19514&t=fOQes8Az26Ln9HkF-0
    - Scenarios: use advanced filters to control data display and utilize pagination to enhance navigation

## Recent Development (from 2023 Q1 onwards)

* [x] #659
* [x] #662
* [x] #663
* [x] #666
* [x] #667
* [x] #687
* [x] #700
* [x] #718
* [x] #722
* [x] #729
* [x] #731
* [x] #745
* [x] #747
* [x] #748
* [x] #756
* [x] #758
* [x] #759
* [x] #761
* [x] #763
* [x] #765
* [x] #767
* [x] #769
* [x] #770
* [x] #771
* [x] #772
* [x] #774
* [x] #776
* [x] #777
* [x] #779
* [x] #781
* [x] #783
* [x] #785 
* [x] #789
* [x] #792

## Migrating from v1 to v2

For the upcoming v2 major release, the main objective will be to remove deprecated props that are no longer needed or utilized in the code base.

### P2
* [ ] v1 to v2 migration guide
* [ ] Address issues identified in #687 for  `Alert`, `Toast`, and `Tag` components
* [ ] Mark `ToastProvider` and `useToast` as deprecated in v2 and plan for their complete removal in the subsequent major release. Update your code to use `ToastManager` and `useToastManager` instead. #687 
* [ ] `AccordionCollapse` will be marked as deprecated in v2 and plan for their complete removal in the subsequent major release. Update your code to use `AccordionContent` instead.
* [ ] Enhance `Tooltip` component. #701
  - [ ] Support light or dark background colors #754 
  - [ ] Hide the arrow by default
* [ ] Table component updates
  - [ ] Introduce `TableHeaderGroup` as alias of `TableHeader`
  - [ ] Deprecate `TableHeaderRow` and replace it with `TableRow`
  - [ ] Deprecate `TableHeaderCell` and replace it with`TableCell`
* [ ] Move the `ref` prop to the outermost element for `Checkbox`, `Radio`, and `Switch` components
  ```js
  const combinedInputRef = useMergeRefs(ref, inputRef)
  ```

### P3
* [ ] Move `Calendar` and `DateInput` components from `@tonic-ui/react-lab` to `@tonic-ui/react`
* [ ] Review the transition delay configuration for all components #691