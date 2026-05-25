# TestCases
testcase backup
@ExtendWith(MockitoExtension.class)
class SwiftRouterEmailGenerationServiceTest {

    @InjectMocks
    private SwiftRouterEmailGenerationService service;

    @Mock
    private SwiftRouterSchedulerConfigService schedulerConfigService;

    @Mock
    private SwiftRouterEmailTemplateRepository templateRepository;

    @Mock
    private SwiftRouterDeliveryRepository deliveryRepository;

    @Mock
    private SwiftRouterExcelGeneratorService excelGeneratorService;

    @Mock
    private SwiftRouterEmailSenderService emailSenderService;

    // --------------------------------------------
    // ✅ COMMON TEST DATA
    // --------------------------------------------

    private TimeWindow getWindow() {
        return new TimeWindow(
                LocalDateTime.now().minusHours(1),
                LocalDateTime.now()
        );
    }

    private SwiftRouterEmailTemplate getTemplate(String html) {
        SwiftRouterEmailTemplate template = new SwiftRouterEmailTemplate();
        template.setEmailTemplate(html);
        return template;
    }

    private void mockEmailConfig() {
        when(schedulerConfigService.resolveSchedulerEmails("ARG_EMAIL_TO", true))
                .thenReturn(List.of("to@test.com"));

        when(schedulerConfigService.resolveSchedulerEmails("ARG_EMAIL_CC", false))
                .thenReturn(List.of("cc@test.com"));
    }

    // --------------------------------------------
    // ✅ 1. SUCCESS CASE (NO DATA)
    // --------------------------------------------

    @Test
    void shouldSendSuccessEmail_whenNoDataFound() {

        TimeWindow window = getWindow();
        mockEmailConfig();

        when(deliveryRepository.findByStatusInAndEndTsBetween(
                anyList(),
                any(Instant.class),
                any(Instant.class)
        )).thenReturn(Collections.emptyList());

        when(templateRepository.findByKey(any()))
                .thenReturn(Optional.of(getTemplate("<h3>Success</h3>")));

        service.generateAndSendEmail("ARG_EMAIL_TO", "ARG_EMAIL_CC", "ARG Daily Report", window);

        verify(emailSenderService).sendEmail(
                eq(List.of("to@test.com")),
                eq(List.of("cc@test.com")),
                eq("ARG Daily Report"),
                contains("Success"),
                isNull(),
                isNull(),
                isNull()
        );

        verify(excelGeneratorService, never()).generateExcelList(any());
    }

    // --------------------------------------------
    // ✅ 2. DATA EXISTS → ATTACHMENT EMAIL
    // --------------------------------------------

    @Test
    void shouldSendReportEmail_whenDataExists() {

        TimeWindow window = getWindow();
        mockEmailConfig();

        when(deliveryRepository.findByStatusInAndEndTsBetween(
                anyList(),
                any(Instant.class),
                any(Instant.class)
        )).thenReturn(List.of(new SwiftDeliveryDetails()));

        when(templateRepository.findByKey(any()))
                .thenReturn(Optional.of(getTemplate("<h3>Report</h3>")));

        ByteArrayResource resource = new ByteArrayResource(new byte[]{1, 2});
        when(excelGeneratorService.generateExcelList(any()))
                .thenReturn(resource);

        service.generateAndSendEmail("ARG_EMAIL_TO", "ARG_EMAIL_CC", "ARG Daily Report", window);

        verify(excelGeneratorService).generateExcelList(any());

        verify(emailSenderService).sendEmail(
                eq(List.of("to@test.com")),
                eq(List.of("cc@test.com")),
                eq("ARG Daily Report"),
                contains("Report"),
                eq(resource),
                anyString(),
                anyString()
        );
    }

    // --------------------------------------------
    // ✅ 3. REQUIRED CONFIG MISSING
    // --------------------------------------------

    @Test
    void shouldThrowException_whenToEmailMissing() {

        TimeWindow window = getWindow();

        when(schedulerConfigService.resolveSchedulerEmails("ARG_EMAIL_TO", true))
                .thenThrow(new ResourceNotFoundException("Missing config"));

        assertThrows(ResourceNotFoundException.class, () ->
                service.generateAndSendEmail("ARG_EMAIL_TO", "ARG_EMAIL_CC", "ARG Daily Report", window)
        );
    }

    // --------------------------------------------
    // ✅ 4. OPTIONAL CC MISSING (SHOULD WORK)
    // --------------------------------------------

    @Test
    void shouldWork_whenCcMissing() {

        TimeWindow window = getWindow();

        when(schedulerConfigService.resolveSchedulerEmails("ARG_EMAIL_TO", true))
                .thenReturn(List.of("to@test.com"));

        when(schedulerConfigService.resolveSchedulerEmails("ARG_EMAIL_CC", false))
                .thenReturn(Collections.emptyList());

        when(deliveryRepository.findByStatusInAndEndTsBetween(
                anyList(),
                any(Instant.class),
                any(Instant.class)
        )).thenReturn(Collections.emptyList());

        when(templateRepository.findByKey(any()))
                .thenReturn(Optional.of(getTemplate("<h3>Success</h3>")));

        service.generateAndSendEmail("ARG_EMAIL_TO", "ARG_EMAIL_CC", "ARG Daily Report", window);

        verify(emailSenderService).sendEmail(
                eq(List.of("to@test.com")),
                eq(Collections.emptyList()),
                any(),
                any(),
                isNull(),
                isNull(),
                isNull()
        );
    }

    // --------------------------------------------
    // ✅ 5. TEMPLATE NOT FOUND
    // --------------------------------------------

    @Test
    void shouldThrowException_whenTemplateMissing() {

        TimeWindow window = getWindow();
        mockEmailConfig();

        when(deliveryRepository.findByStatusInAndEndTsBetween(
                anyList(),
                any(Instant.class),
                any(Instant.class)
        )).thenReturn(Collections.emptyList());

        when(templateRepository.findByKey(any()))
                .thenReturn(Optional.empty());

        assertThrows(ResourceNotFoundException.class, () ->
                service.generateAndSendEmail("ARG_EMAIL_TO", "ARG_EMAIL_CC", "ARG Daily Report", window)
        );
    }

    // --------------------------------------------
    // ✅ 6. EXCEL FAILURE
    // --------------------------------------------

    @Test
    void shouldThrowException_whenExcelFails() {

        TimeWindow window = getWindow();
        mockEmailConfig();

        when(deliveryRepository.findByStatusInAndEndTsBetween(
                anyList(),
                any(Instant.class),
                any(Instant.class)
        )).thenReturn(List.of(new SwiftDeliveryDetails()));

        when(templateRepository.findByKey(any()))
                .thenReturn(Optional.of(getTemplate("<h3>Report</h3>")));

        when(excelGeneratorService.generateExcelList(any()))
                .thenThrow(new RuntimeException("Excel failed"));

        assertThrows(RuntimeException.class, () ->
                service.generateAndSendEmail("ARG_EMAIL_TO", "ARG_EMAIL_CC", "ARG Daily Report", window)
        );
    }
}



@ExtendWith(MockitoExtension.class)
class SwiftRouterEmailSchedulerTest {

    @InjectMocks
    private SwiftRouterEmailScheduler scheduler;

    @Mock
    private SwiftRouterSchedulerExecutionService executionService;

    @Mock
    private SwiftRouterEmailGenerationService generationService;

    // ✅ ARG scheduler
    @Test
    void shouldTriggerArgScheduler() {

        TimeWindow window = new TimeWindow(
                LocalDateTime.now().minusHours(1),
                LocalDateTime.now()
        );

        when(executionService.getTimeWindow(anyString()))
                .thenReturn(window);

        scheduler.sendArgEmail();

        verify(generationService).generateAndSendEmail(
                anyString(),
                anyString(),
                anyString(),
                eq(window)
        );
    }

    // ✅ DIGITAL scheduler
    @Test
    void shouldTriggerDigitalScheduler() {

        TimeWindow window = new TimeWindow(
                LocalDateTime.now().minusHours(1),
                LocalDateTime.now()
        );

        when(executionService.getTimeWindow(anyString()))
                .thenReturn(window);

        scheduler.sendDigitalEmail();

        verify(generationService).generateAndSendEmail(
                anyString(),
                anyString(),
                anyString(),
                eq(window)
        );
    }
}
