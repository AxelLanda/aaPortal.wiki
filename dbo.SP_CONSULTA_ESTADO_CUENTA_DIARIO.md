USE [VASA]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
	-- =============================================
	-- Author:		Martin Pastora
	-- Create date: 26/06/2018
	-- Description:	Procedimiento de control para realizar
	-- validación de tipos de reporte
	-- =============================================
CREATE PROCEDURE [dbo].[SP_CONSULTA_ESTADO_CUENTA_DIARIO]
	@Pv_tipoReporte CHAR(1),
	@Pn_AnclaMes	numeric(6,0),
	@Pn_numeroCuenta  INT
	
AS
BEGIN
	DECLARE @Ld_fecha DATETIME,
		@Ln_anio INT,
		@Ln_mes INT,
		@Ln_cuantos INT
	
	SET NOCOUNT ON;
	select @Ln_cuantos = 0
	SELECT @Ln_anio = LEFT(@Pn_AnclaMes,4)
	SELECT @Ln_mes = CONVERT(INT,RIGHT(@Pn_AnclaMes,2))

	IF @Pv_tipoReporte = 'C'
	BEGIN
		select 	@Ln_cuantos = count(*) from PCMCAB01 where @Pn_numeroCuenta = @Pn_numeroCuenta AND year(FECHA_CIERRE_LIQ_ACT) = @Ln_anio and month(FECHA_CIERRE_LIQ_ACT) = @Ln_mes
		IF @Ln_cuantos > 0
		BEGIN
		    set @Ln_cuantos = 0
			select 	@Ln_cuantos = count(*) FROM DIGIENT.dbo.EstadoCuentaVista_Enc WHERE AnclaMes = @Pn_AnclaMes and NumeroCuenta = @Pn_numeroCuenta and tipoReporte = @Pv_tipoReporte
			IF @Ln_cuantos > 0 
			begin
			EXEC DIGIENT.dbo.EstadoCuentaConsultaCorte @Pv_tipoReporte, @Pn_AnclaMes, @Pn_numeroCuenta	
			end
			else			
			begin
			EXEC DIGIENT.dbo.EstadoCuentaNoMercadeableEnc_Previa  @Pn_AnclaMes, @Pn_numeroCuenta	
			end
		END
		ELSE
		BEGIN
			RAISERROR('Msg Automatico: No tiene registros que mostrar',16,1) 
		END
	END
	ELSE
	BEGIN
		SELECT @Ld_fecha = CONVERT(VARCHAR(10), GETDATE(), 120) 
		EXEC DIGIENT.dbo.EstadoCuentaDiarioEnc_Previa @Pv_tipoReporte, @Ld_fecha, @Pn_numeroCuenta
	END

END

GO